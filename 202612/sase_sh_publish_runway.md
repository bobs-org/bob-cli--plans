---
tier: epic
title: sase.sh publish runway for the SASE essay
goal: "Once Bryan finishes ~/bob/sase_blog_contents.md, publishing it is mechanical: one
  fail-closed converter writes his exact words to sase.sh. The site has no July or May
  ghost posts, no hard-coded slug couplings, and no publish-day landmines. Every other
  channel is a pre-ordered human checklist with copy slots.

  "
decisions:
  may_drafts:
    ask: Should the nine May draft posts be deleted along with the July post?
    choices:
      delete: Remove all nine May drafts too; git history keeps their text
      keep: Keep them as draft:true files; the generic no-draft-leak check guards them
    default: delete
    why:
      Public, ghost-written, stale, and pinned by slug; the real backlog lives in the
      vault
    answer: delete
  polls:
    ask:
      Should the conclusion's polls use GitHub Discussions polls (enabling Discussions)?
    choices:
      discussions:
        Enable Discussions on sase-org/sase; you create native polls before publish
      issues: Keep the planned type:poll issues; no repo-settings change
    default: discussions
    why: Native poll format and keeps poll traffic out of the issue tracker
    answer: issues
  launch_note:
    ask:
      Should an agent scaffold a sase_blog_launch project note with one Blocked task per
      channel?
    default: true
    why: Day-ordered tasks with copy slots make launch week a walk, not improvisation
    answer: true
  memory_frozen_essays:
    ask: Should sase's docs_writing.md memory gain the frozen-published-essay rule?
    memory:
      - docs_writing.md
    default: false
    answer: true
phases:
  - id: retire-posts
    title: Retire old posts and remove July-slug couplings
    depends_on: []
    size: medium
    description:
      "retire-posts: delete the July post (and the May drafts per decision), redirect
      legacy URLs to /blog/, strip the launch-essay chapter from the PDF handbook
      tooling, and make the deploy-artifact check derive the post set from frontmatter."
  - id: blog-ready
    title: Blog configuration and frozen-essay guards
    depends_on:
      - retire-posts
    size: medium
    description:
      "blog-ready: enable footnotes, required excerpts, and an author byline; emit
      per-post OG alt text and dimensions; scan blog posts for sase.sh URLs; exempt
      published posts from current-terminology guards; and document the frozen-essay
      rule."
  - id: blog-import
    title: Fail-closed vault-to-post converter and recipes
    depends_on:
      - blog-ready
    size: medium
    description:
      "blog-import: add tools/blog_import, a deterministic converter with a word-token
      invariant and hard gates; add the blog-preview and blog-publish recipes; add a CI
      fixture check that builds a converted fixture post strictly."
  - id: launch-tools
    title: Post card, portable mirror, and live verification
    depends_on:
      - blog-import
    size: medium
    description:
      "launch-tools: add a title-card mode to render_social_card used when the note has
      no image, a portable absolute-URL Markdown variant in dist/, and the
      blog-verify-live recipe."
  - id: launch-readiness
    title: Fire drill, live checks, and GitHub launch settings
    depends_on:
      - launch-tools
    size: small
    description:
      "launch-readiness: verify the deployed site state, run a build-only preview
      against the real vault note without editing it, apply GitHub topics and the polls
      setting, settle analytics with Bryan, and report the remaining human steps."
  - id: launch-note
    title: Vault launch checklist project
    depends_on: []
    size: small
    description:
      "launch-note: when the decision is on, create the sase_blog_launch project note
      through bob's writers, with day-ordered channel tasks that stay Blocked until the
      v1 draft is done; otherwise close as a no-op."
proposed_by: bbugyi200.athena.1kp
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-06 17:07:52
status: wip
---

- **PROMPT:**
  [prompts/202612/sase_sh_publish_runway.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/sase_sh_publish_runway.md)

# sase.sh publish runway for the SASE essay

## Context

This epic implements the parts of the sase project's research report
`202612/sase_sh_publish_runway/sase_sh_publish_runway.md` (in the `sase--research`
sidecar, with five swarm reports beside it) that the planner agrees with. Everything
needed is restated here.

**Where the work happens.** Every phase except `launch-note` changes the **sase repo**
(`sase-org/sase`; sase.sh is its MkDocs site). Phase agents run in bob-cli workspaces,
so each one must:

1. Open the repo with `/sase_repo` (`sase repo open sase -r "<why>"`). Work only in the
   printed path. Read the `AGENTS.md` it names before editing.
2. Read the sase memory it needs through `sase memory read <note> -p sase -r "<why>"`:
   `lint_and_test.md` always, `docs_writing.md` before touching `docs/` or
   `mkdocs*.yml`, and `tools.md` before adding or changing anything under `tools/`.
3. Verify with `sase tool run check` from the sase checkout root (sase
   `decisions:guarded-recipes`, `decisions:check-full-is-explicit`; never run
   `just check-full`). Use `/sase_monitor` for anything that will not fit inline,
   especially `just docs-pdf-check`, which installs Playwright Chromium.
4. Let the host finalizer commit and push the sase checkout (sase
   `decisions:host-owned-completion`). Every push to sase `master` deploys sase.sh
   through the Deploy Docs workflow in about 2–3 minutes, so a phase must leave the site
   deployable.

No phase touches bob-cli source, `Cargo.toml`, or `CHANGELOG.md`. sase uses
release-please, so no phase edits sase's `CHANGELOG.md` either.

**Ground rules that hold in every phase:**

- **No agent ever edits Bryan's essay or any other vault prose.**
  `~/bob/sase_blog_contents.md` is author-owned (bob-cli
  `decisions:prose-notes-are-owned-prose`). Phases may _read_ it. Convention fixes in
  that note (pseudo-footnotes, `title:`/`slug:`, alt text) are Bryan's, and agents only
  _report_ them.
- **No LLM anywhere in the publish path.** The converter is deterministic code.
- **Previews never write into the sase repo tree.** The repo is public, every push
  deploys, and host finalizers commit whatever is in an agent's workspace.
- **Build nothing beyond this plan:** no `sase blog` command, no sase-core work (this is
  site build glue, not shared backend behavior: sase `decisions:rust-core-required`), no
  MkDocs plugins or hooks (`tools/check_docs` allowlists only search, redirects, blog,
  and rss), no generator migration (Zensical, ProperDocs, MkDocs 2.0), no auto-posters,
  no newsletter, no on-site comments, and no podcast edition. One post exists, so build
  the smallest reusable shape for it (sase `decisions:corpus-before-mechanism`, in
  spirit).
- **Keep `mkdocs.yml` free of custom YAML tags** (`!ENV`, `!!python/name:`). Three repo
  tools read it with `yaml.safe_load` (`tools/curate_docs_pdf_nav`,
  `tools/postprocess_docs_pdf`, and others) and would crash.
- Posts use static PNG/SVG images, never fenced Mermaid.

**Verified state (2026-12-06, sase `master` at `8c836e29fd`).** The stack is MkDocs 1.6
with Material 9.7.x (`blog`, `rss`, `redirects`, `search`) and `strict: true`.
`docs/blog/posts/` holds the July post `structured-agentic-software-engineering.md`
(live; agent-drafted, then edited by about 41 later commits) and nine `draft: true` May
posts:

- `axe-background-daemon`
- `beads-and-sdd`
- `changespecs-in-practice`
- `commit-workflows-plugins`
- `macros-in-depth`
- `prompt-widget-and-nvim`
- `telegram-mobile-agents`
- `whats-next-memory-mobile-web`
- `why-coding-agents-need-orchestration`

The July slug is hard-coded in:

- `Justfile` `docs-deploy-artifact-check` (it checks the exact slug, requires exactly
  one post directory, greps the homepage link, and holds a hand list of draft slugs)
- `mkdocs-pdf.yml` (`!blog/posts/...` in `exclude_docs`)
- `tools/curate_docs_pdf_nav` (`LAUNCH_ESSAY` and its nav append)
- `tools/postprocess_docs_pdf` (`_is_handbook_source` and the launch-essay append in
  `_load_chapters`)
- `tools/validate_docs_pdf`: the `"SASE Wraps Agent CLIs, Not Models"` sentinel and the
  July post's outline title. Confirm which `REQUIRED_OUTLINE_TITLES` entry belongs to
  the July post before removing it.
- `docs/javascripts/pdf-numbering.js` (chapter 6)
- `docs/templates/pdf/front.html.j2` (the "The SASE launch essay" TOC line)
- `README.md:152` ("Guide-tier handbook and launch essay in one document")
- `docs/index.md:151` (the footer "Launch essay" link)
- `docs/blog/index.md` (its "Start Here" section and a frontmatter description that
  names the launch post)
- `docs/_meta/url_contract.txt:20`
- `docs/_redirects:5-6`: two redirects chain _to_ the July URL
- `tests/_macro_terminology_docs.py:71,192` (allowlist entries)
- three `docs/images/blog/*.prompt.md` image briefs that exist only for the July post
- the generated `docs/README.md` and `docs/llms.txt`

The `footnotes` extension is off. `post_excerpt` defaults to `optional`. There is no
`docs/blog/.authors.yml`, and `extra.analytics.token` is `""`.
`docs/overrides/main.html` emits `og:image:width/height/alt` only for the default site
card. `tools/check_docs_urls` does not scan sase.sh URLs written inside
`docs/blog/posts/`. The announce bar, generated by `tools/render_applicability`, links
`/getting_started/` (a redirect) instead of `/start/`. The lead researcher showed that,
once the inbound links are fixed, the strict build passes with zero live posts and RSS
writes a valid empty feed.

**The vault note today** (`~/bob/sase_blog_contents.md`) is a prose note: 148 lines with
`parent`, `type: "[[prose]]"`, `summary`, and `created` frontmatter. Its body has
bob-numbered headings (`## 1. What is SASE?`, `### 1.1 Prompt language (macros)`), 66
zettel arrow lines (`→ [[sase_blog_zettel/<stem>|<Label>]]`), 17 `TODO`s, inline
pseudo-footnote markers (`SASE[1]`, `meta-harness[2]`), and pseudo-footnote definitions
in a `(1): TODO …` / `(a): …` form. `bob prose list` no longer flags these, because its
`pseudo-footnote` finding only matches `[label]:` definitions. **The converter is
therefore the only gate. Do not rely on `bob prose list` as a pre-gate.**

## Phase retire-posts: Retire old posts and remove July-slug couplings

One landing that leaves the site with zero live posts and every coupling gone.

1. Delete `docs/blog/posts/structured-agentic-software-engineering.md`.

   > [!decision] may_drafts = delete Also delete all nine May drafts listed in Context.

   > [!decision] may_drafts = keep Leave the nine drafts in place as `draft: true`. The
   > generic deploy check (step 5) must still prove that none of them leak into `site/`.

2. **Redirects.** In `docs/_redirects`, send the July URL
   `/blog/posts/structured-agentic-software-engineering/` to `/blog/` with a 301. Also
   re-point the two chained entries (`/blog/posts/why-coding-agents-need-orchestration/`
   and `/series/agentic-software-engineering/`) straight to `/blog/`, so no redirect
   chains remain. Keep the `url_contract.txt` line, because `check_docs_urls` follows
   redirects.
3. **Blog index and homepage.** Rewrite `docs/blog/index.md` to be evergreen: no post
   links, no "drafts in the repository" sentence, and a frontmatter description that no
   longer mentions a launch post. The blog plugin lists posts itself. Change the
   homepage footer link in `docs/index.md` to a "Blog" link pointing at `blog/`. Fix the
   announce-bar link at its generator (`tools/render_applicability`) to `/start/`, then
   regenerate.
4. **PDF handbook: remove the essay chapter permanently.** The handbook is a reference
   manual, and re-pointing the chapter at the new essay would keep the coupling. Delete
   the launch-essay logic from `tools/curate_docs_pdf_nav`,
   `tools/postprocess_docs_pdf`, `mkdocs-pdf.yml`, `docs/javascripts/pdf-numbering.js`,
   and `docs/templates/pdf/front.html.j2`. Drop the July sentinel and outline title from
   `tools/validate_docs_pdf`. Fix `README.md:152`'s handbook description. Update
   `tests/test_docs_pdf_tools.py` and any other test that encodes the essay chapter.
5. **Generic deploy-artifact check.** Replace the slug and count assertions in
   `docs-deploy-artifact-check` with a small, tested helper under `tools/`. The
   `Justfile` recipe should call the helper rather than inline more shell. The helper
   must:
   - derive the expected post set from `docs/blog/posts/*.md` frontmatter: the non-draft
     posts, each at its `slug:`, falling back to the file stem;
   - require `site/blog/posts/<slug>/index.html` for each expected post, and no other
     directory under `site/blog/posts/`. It must handle zero posts, where the directory
     may be absent;
   - assert that no draft slug appears anywhere in `site/`;
   - keep the retired-path assertions (`hello-sase-your-first-15-minutes`,
     `why-coding-agents-need-orchestration`, `series/agentic-software-engineering`) and
     add the July slug to them, so the deleted post cannot quietly return.

   Replace the homepage `href="blog/posts/structured-…"` grep with one for the new
   `blog/` footer link. Unit-test zero posts, one post, a stray directory, and a draft
   leak.

6. **Leftovers.** Drop both July entries from `tests/_macro_terminology_docs.py`. Delete
   the three July-only briefs: `docs/images/blog/one_prompt_provider_clis.prompt.md`,
   `prompt_burrito.prompt.md`, and `window_farm_vs_control_tower.prompt.md`. **Keep
   every other file in `docs/images/blog/`.** README, the homepage video poster, PyPI's
   README rewrite in `pyproject.toml`, and the `demos/Justfile` targets all use them.
   Run `just fix` to regenerate `docs/README.md` and `docs/llms.txt`. Finish with a
   `git grep` for the July slug and title that returns only the redirect, URL-contract,
   and retired-path lines.

**Accept when:** CI's Deploy Docs sequence passes locally, in order: `just docs-check`
(strict build plus `check_docs_urls`), then `just docs-pdf-check`, then
`just docs-deploy-artifact-check`. `sase tool run check` also passes. The live 301 is
verified after deploy in `launch-readiness`.

## Phase blog-ready: Blog configuration and frozen-essay guards

Make the blog ready for a long, footnoted, personal essay. This phase changes no post.

1. **`mkdocs.yml`.** Add the `footnotes` Markdown extension. Set the blog plugin's
   `post_excerpt: required`, so a post with no `<!-- more -->` becomes a hard build
   error instead of dumping the whole essay onto `/blog/`. Check that `draft: true`
   files (if `may_drafts = keep`) do not trip that requirement.
2. **Byline.** Add `docs/blog/.authors.yml` with one author, id `bryan`: name Bryan
   Bugyi, the GitHub profile avatar (`https://github.com/<login>.png`; confirm the login
   with `gh api user`), and a link to the GitHub profile. Posts then declare
   `authors: [bryan]`.
3. **Per-post social metadata.** Add `image_alt` (and optional `image_width` and
   `image_height`) to `BLOG_ONLY_KEYS` in `tools/check_docs`. Make `check_docs` reject a
   blog post that sets `image` without `image_alt`. In `docs/overrides/main.html`, emit
   `og:image:alt` and `twitter:image:alt` for per-post images from `image_alt`, and
   `og:image:width`/`og:image:height` when the dimensions are present. Keep the
   default-card branch unchanged. Also emit `article:author` for posts with `authors`.
   No JSON-LD.
4. **URL checking.** Extend `tools/check_docs_urls` to collect every `https://sase.sh/…`
   URL written in `docs/blog/posts/*.md` and validate it against the built site, the
   same way README deep links are validated. Essays use absolute sase.sh links so the
   same text works in mirrors. Add tests in `tests/test_docs_urls.py`.
5. **Frozen essays.** A published essay is a dated historical record ("I named them
   xprompts because…" is true about the past). Add `docs/blog/posts/` to the exempt set
   of each current-terminology guard that scans `docs/`, with a reason string:
   - `tests/_macro_terminology_docs.py` (via `tests/test_macro_terminology.py`)
   - `tests/test_agent_session_terminology.py`
   - `tests/test_sase_turn_terminology.py`
   - any other guard that `rglob`s `docs/` for stale terms

   Without the exemption, the essay's planned xprompt-naming joke would fail
   `just check` on publish day, and sweeping rename commits would rewrite the essay the
   way they rewrote the July post. Add a test proving that a `docs/blog/posts/*.md` path
   is exempt in each guard. Add the rule to `docs/contribute/writing-docs.md` next to
   its `blog/` tier line: "Published posts are dated records: never edit one for renames
   or terminology; append a dated _Update:_ note instead. Posts generated by
   `tools/blog_import` are edited only through their source note."

   > [!decision] memory_frozen_essays If on, also add one line carrying the same rule to
   > the sase project's `sase/memory/docs_writing.md` (read it first with
   > `sase memory read docs_writing.md -p sase`), following `/sase_memory_write`'s
   > edit-and-republish steps in the sase checkout (`sase memory init`). If off, change
   > no memory.

**Accept when:** a throwaway fixture post (never committed, built in a temp copy of
`docs/` + `mkdocs.yml`) with footnotes, `authors: [bryan]`, `<!-- more -->`, an
admonition, a `???` collapsible block, an image with `image_alt`, and an absolute
sase.sh link builds strictly. Its page shows the byline, rendered footnotes, and the
per-post OG alt tags, and `/blog/` shows only the excerpt. The same post without
`<!-- more -->` fails the strict build, and with a broken sase.sh link fails
`check_docs_urls`. `just docs-check` and `sase tool run check` pass on the real tree.

## Phase blog-import: Fail-closed vault-to-post converter and recipes

Add `tools/blog_import`, an executable Python script in the style of the other `tools/`
scripts (stdlib plus PyYAML). It is deterministic, has no network access, and contains
no model. The vault note is the only prose source, and the converter's job is to prove
that the words on sase.sh are the words in the vault. The note path is an argument, so
nothing in the sase repo is specific to Bryan's vault.

**Modes.**

- **Draft (preview) mode** renders whatever it can and prints a numbered _publish
  blockers_ report. Content gates are reported, not fatal.
- **Publish mode** fails closed: the first run with any blocker exits non-zero, listing
  every blocker with its note line number and a fix hint.

Structural gates are fatal in both modes.

**Contract.**

| Vault input                                                                                                                                     | Output / behavior                                                                                                                                                                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Frontmatter `title`, `slug`, `summary`, `image`, `image_alt`, `links`                                                                           | `title`; `slug`; `description` ← `summary`; `image`/`image_alt` (+ `image_width`/`image_height` read from the header of a PNG; other formats omit them); `links` passed through; `authors: [bryan]`; `date`                                                                                                       |
| Frontmatter `parent`, `type`, `created`, `section_numbers`, `template`, `extracted_*`                                                           | Dropped (bob keys)                                                                                                                                                                                                                                                                                                |
| Any other frontmatter key                                                                                                                       | **Structural failure** (catches typos like `slugg:`)                                                                                                                                                                                                                                                              |
| Missing `title` or `slug`                                                                                                                       | Content gate; draft mode uses placeholders                                                                                                                                                                                                                                                                        |
| `date`                                                                                                                                          | First publish sets today's America/New_York date. Re-publishing **keeps the existing post file's `date`**, because the RSS `guid` is the permalink and the item date must not move                                                                                                                                |
| Bob section numbers (`## 1. Title`, `### 1.1 Title`, `#### 1.1.1 Title`)                                                                        | Stripped                                                                                                                                                                                                                                                                                                          |
| Lines that are only `→ [[target\|Label]]` (zettel arrows)                                                                                       | Dropped (album scaffolding)                                                                                                                                                                                                                                                                                       |
| `%%comments%%`, trailing `^block-id`                                                                                                            | Stripped                                                                                                                                                                                                                                                                                                          |
| `[^n]` footnote refs/defs                                                                                                                       | Passed through. An unmatched ref or def is a structural failure                                                                                                                                                                                                                                                   |
| `TODO`, `[VERIFY:`, `NEXT:`                                                                                                                     | Content gate                                                                                                                                                                                                                                                                                                      |
| Pseudo-footnotes: an inline `word[1]` / `word[a]` marker, or a `(1):`, `(a):`, `[1]:`, or `[a]:` definition line                                | Content gate (hint: convert to `[^1]`)                                                                                                                                                                                                                                                                            |
| Any other `[[wikilink]]` or `![[embed]]`                                                                                                        | Structural failure (private vault links cannot ship; hint: use `![alt](path)` for images)                                                                                                                                                                                                                         |
| `![alt](relative/path.png)`                                                                                                                     | File resolved against the note's directory, then the vault root (the nearest ancestor with `.obsidian/`), copied to `docs/images/blog/<slug>/`, and emitted as a relative path from the post. Missing file or empty alt is a structural failure; a file over 500 KB warns. Remote images are a structural failure |
| `[text](https://sase.sh/...)` and other absolute `https://` links                                                                               | Kept as-is (`check_docs_urls` validates the sase.sh ones). Relative links are a structural failure                                                                                                                                                                                                                |
| `> [!type] T` / `> [!type]- T` / `> [!type]+ T` callouts, where the type is a Material admonition type                                          | `!!! type "T"` / `??? type "T"` / `???+ type "T"` with the body de-quoted and indented                                                                                                                                                                                                                            |
| Unknown callout types, `> [!summary]` section-summary callouts, `==highlight==`, inline fields `[k:: v]`, fenced `mermaid`, tag-shaped raw HTML | Structural failure, each with a hint                                                                                                                                                                                                                                                                              |
| Code fences and inline code                                                                                                                     | Copied verbatim and never scanned by content gates                                                                                                                                                                                                                                                                |

**Output.** `docs/blog/posts/<slug>.md` contains the frontmatter, then one HTML comment
marker
(`Generated by tools/blog_import from the author's note; edit the source note, never this file.`),
the preamble (text before the first `##`), `<!-- more -->` unless the note already has
one, and then the sections. Every heading level is preserved. Verify that the rendered
page has exactly one H1 (from the theme title or an emitted `# {title}`). The output is
formatted with the repo's own prettier configuration (`proseWrap: always`,
`printWidth: 88`), so `fmt-md-check` passes.

Until `launch-tools` lands, a note without `image:` simply gets the site's default card.

**Word-token invariant.** After conversion and prettier, the sequence of word tokens
(`\w+`) in the output body, outside code, comments, and generated markers, must equal
the source's sequence minus the documented stripped scaffolding (zettel arrows, section
numbers, comments, block ids). Any mismatch fails publish mode with a diff of the first
divergence. This is the mechanical form of "nothing may touch his words in transit"
(bob-cli `decisions:prose-notes-are-owned-prose`).

**Recipes** (add them to the sase `Justfile` near the docs recipes):

- `just blog-preview NOTE [--build-only]` copies `docs/`, `mkdocs.yml`, and whatever the
  build needs (overrides, `_includes`, ...) into a fresh temp dir. It imports there in
  draft mode, prints the blockers report, and runs `mkdocs serve -a 0.0.0.0:8000` so
  Bryan can read the post on his phone over the tailnet. `--build-only` runs
  `mkdocs build --strict` in the temp dir instead and exits; agents and tests use it. It
  never writes into the repo tree.
- `just blog-publish NOTE` runs publish mode into the repo tree, writing the post and
  its assets. It then runs prettier, `tools/check_docs`, the terminology tests' blog
  scope, a strict build, and the deploy-artifact helper. It must also leave CI's
  docs-deploy sequence green, without running the PDF build. It prints the resulting
  `git diff --stat`. Running it twice produces no diff.
- `just blog-fixture-check` converts a committed fixture note
  (`tests/fixtures/blog_import/`) into a temp copy of the site and builds it strictly.
  It exercises footnotes, excerpt, byline, a callout, a collapsible block, an image, and
  an absolute sase.sh link. Wire it into CI's docs job (or `docs-check`) so the blog
  configuration is exercised on every push even while zero posts are live.

**Tests** (`tests/test_blog_import.py`, with the fixture vault under
`tests/fixtures/blog_import/`):

- every transform row above has a passing test;
- every gate has a failing test that asserts its message and line number;
- draft vs publish behavior;
- idempotent re-import, including `date` preservation;
- invariant violations are caught;
- the real note's current shapes (the arrow lines, `SASE[1]`, and `(1): TODO …`
  definitions) are recognized.

**Accept when:** the tests and `just blog-fixture-check` pass, and `sase tool run check`
passes. Running `just blog-preview <fixture> --build-only` leaves `git status` in the
sase checkout clean.

## Phase launch-tools: Post card, portable mirror, and live verification

1. **Title card.** Add a title-card mode to `tools/render_social_card`: a 1200×630 PNG
   rendered from a post title (and optional subtitle) with the existing bundled FiraCode
   fonts and site palette. It must be deterministic, so the same input gives the same
   bytes. When the vault note sets no `image:`, `tools/blog_import` renders
   `docs/images/blog/<slug>/card.png` with this mode and sets `image_alt` to the title
   text. A note-supplied `image:` + `image_alt` always wins (for example, a cropped TUI
   still). Because crawlers cache images by URL, the card filename carries the slug; do
   not overwrite a published card in place. Test the dimensions, determinism, and the
   converter fallback.
2. **Portable variant.** `just blog-publish` also writes `dist/blog/<slug>.portable.md`;
   `dist/` is already gitignored. The portable variant has:
   - absolute `https://sase.sh/...` image URLs;
   - admonitions as `<details><summary>` (collapsible) or blockquotes;
   - no `<!-- more -->` and no generator marker;
   - minimal frontmatter (`title`, `description`, `canonical_url`);
   - a closing "Originally published at <canonical URL>" line.

   This is one portable dialect, not per-platform builds. It serves an optional DEV or
   Hashnode paste on day 7 or later. Medium imports from the URL and needs nothing. Test
   it.

3. **`just blog-verify-live SLUG`.** A stdlib-only checker against `https://sase.sh`
   that reports pass, fail, or warn per check:
   - the post URL returns 200;
   - its canonical link equals the post URL;
   - `og:title`, `og:description`, `og:url`, `og:image`, and `og:image:alt` are present;
   - the og:image URL returns 200 with an image content type;
   - `/blog/` lists the post;
   - the RSS feed (`feed_rss_created.xml`) has an item for the post URL;
   - the July URL and both re-pointed legacy paths return 301 to `/blog/` (checked
     without following redirects);
   - the Cloudflare analytics beacon is present (warn-only).

   Unit-test it against saved HTML/XML fixtures and a local stub server. No tests may
   hit the network.

**Accept when:** the new tests pass, `just blog-fixture-check` still passes with the
title-card fallback in play, and `sase tool run check` passes.

## Phase launch-readiness: Fire drill, live checks, and GitHub launch settings

This phase runs after the earlier phases have deployed. It changes no sase source unless
the fire drill exposes a converter gap.

1. **Live state.** Confirm with `curl -sI` (no redirect following) that the July URL and
   both legacy paths return 301 to `/blog/`. Check that `/blog/` is evergreen with no
   post links, that `feed_rss_created.xml` is valid XML with zero items, and that the
   announce bar links `/start/`. A failure here is a bug in the owning phase's work: fix
   it here, with tests.
2. **Fire drill on the real note.** Run
   `just blog-preview ~/bob/sase_blog_contents.md --build-only`. Treat the vault as
   **read-only**. Expected publish blockers are the TODOs, the pseudo-footnotes, and the
   missing `title:`/`slug:`. Any _structural_ failure on syntax Bryan legitimately uses
   is a converter gap: extend `tools/blog_import`, with tests, if the syntax belongs in
   the contract. Otherwise record the vault change Bryan needs. Confirm that
   `git status` in the sase checkout stays clean apart from any converter fix.
3. **GitHub launch settings** on `sase-org/sase`, authorized by this plan's approval.
   Use `gh repo edit sase-org/sase --add-topic ...` to set a small set of accurate
   topics. Start from `ai-agents`, `coding-agents`, `agentic-coding`, `claude-code`,
   `codex`, `developer-tools`, `tui`, `python`, `rust`, and drop any that do not
   describe the repo.

   > [!decision] polls = discussions Also run
   > `gh repo edit sase-org/sase --enable-discussions`. Bryan creates the conclusion's
   > polls himself (the API cannot create polls).

   > [!decision] polls = issues Leave Discussions disabled.

   The custom social preview has no API. List it for Bryan: upload the existing
   `docs/images/sase_social_card.png` in the repo settings.

4. **Analytics.** Ask Bryan once with `/sase_questions`:
   - **(a) Paste the site token.** It is a public value and safe to commit. If he pastes
     it, set `extra.analytics.token` in `mkdocs.yml` as a plain string and verify the
     beacon renders in a built page.
   - **(b) Automatic setup.** He enables Cloudflare's automatic Web Analytics injection
     for sase.sh and the repo hook stays empty, which avoids double beacons.
   - **(c) Later.** Nothing changes.
5. **Report.** End with a concise checklist of what remains human:
   - the vault blockers from step 2;
   - the social preview upload;
   - polls creation;
   - analytics, if (c);
   - the slug choice (`why-i-built-sase` is the research's suggestion);
   - the publish-day runbook (below).

   Record the checklist on the phase bead as well.

**Accept when:** steps 1–3 are verified, step 4 is answered or deferred, and any
converter fix passes its tests and `sase tool run check`.

## Phase launch-note: Vault launch checklist project

> [!decision] launch_note = no Make no vault writes. Close the phase with a note saying
> Bryan will build his own launch checklist.

When on, create the project note `sase_blog_launch` (parent `[[sase_blog]]`) in the
vault, using **bob's own writers**: project-note capture, task and dependency writers,
and `--dry-run` previews first. Read `docs/capture.md`, `docs/projects.md`, and
`docs/task-anatomy.md` in bob-cli for the current grammar. If a needed shape has no bob
writer, stop and report it instead of hand-editing managed lines.

- Its `^prj` task ("The SASE essay is launched on every channel in order!") depends on
  `[[sase_blog#^v1-draft]]`, the same way `sase_pre_blog`'s does. Every resident task
  then stays Blocked and out of the review walk until the v1 draft is done (bob-cli
  `decisions:projects-block-from-prj-line`, `decisions:task-deps-are-depends-on-links`).
- Add one task per step, in this order, each with an empty copy slot where copy is
  needed. Bryan writes all copy himself, so agents leave every slot empty:
  1. Fix the vault conventions that `just blog-preview` reports. Choose
     `title:`/`slug:`.
  2. Create the conclusion's polls (Discussions or `type:poll` issues, per the `polls`
     decision). Upload the GitHub social preview.
  3. Publish:
     1. re-derive the footnote stats;
     2. run `just blog-preview` and read the whole post on the phone;
     3. run `just blog-publish` and review the diff against the vault;
     4. land it and wait for Deploy Docs;
     5. run `just blog-verify-live <slug>` and the LinkedIn Post Inspector.
  4. Day 0, Hacker News: a regular link submission (a blog essay is off-topic for Show
     HN), the post's own title of at most 80 characters, and a first comment. Stay
     present for 2–4 hours. _Copy: HN title, first comment._
  5. Day 0, LinkedIn: a feed post plus a Featured link. _Copy._
  6. Day 0, X / Bluesky: a post with the TUI GIF; expectations are low. _Copy._
  7. Days 1–3: fix on sase.sh anything HN found confusing, add the HN URL to the note's
     `links:`, and re-publish.
  8. Days 1–3, Reddit: one or two subreddits, after reading each sidebar. Avoid
     r/programming (LLM content restricted) and r/opensource (bans AI-focused projects).
     _Copy._
  9. Day 1, email: a short personal list (the `agent_swe` and SASE-vision paper
     authors). _Copy._
  10. Day 7+, optional mirrors: Medium web-import from the URL; DEV or Hashnode paste of
      `dist/blog/<slug>.portable.md` with the canonical URL. Skip Substack, Lobsters,
      and any paid API.
- After writing, run `bob task reconcile` (or the hook bob's docs name). Confirm with
  bob's project and task checks that the note is valid and every task is Blocked, and
  that `bob vault-sync` carries it. Report the note path and task count.

**Accept when:** the note exists, validates under bob's checks, and every resident task
is Blocked behind the v1 draft. No other vault note is changed, apart from catalog lines
that bob's own sync writes (for example, `sase_blog`'s projects catalog).

## Publish-day runbook (for reference; human, after this epic)

1. Re-derive the footnote stats. Confirm `just blog-preview` reports zero blockers.
2. `just blog-preview ~/bob/sase_blog_contents.md`: read it all on the phone, fix in the
   vault, and repeat.
3. `just blog-publish ~/bob/sase_blog_contents.md`. Review the diff (the prose must
   match the vault), then land it.
4. Wait about 2–3 minutes for Deploy Docs. Run `just blog-verify-live <slug>` and the
   LinkedIn Post Inspector.
5. Walk the `sase_blog_launch` tasks in order (days 0, 1–3, and 7+).
6. After launch week the essay is frozen. It changes only through dated _Update:_ notes.

## Out of scope (deliberately)

Show HN (save it for when a stranger can install SASE in minutes), on-site comments,
newsletter or podcast editions, auto-posting to any channel, Hashnode's paid API, any
`bob` change (the `pseudo-footnote` finding's `[label]:`-only scope is documented
behavior, and the converter gate covers the essay), and the roughly 20 `sase_pre_blog`
product tasks. This is an editorial release, not a product v1.0.
