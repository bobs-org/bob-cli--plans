---
tier: tale
size: medium
title: Finish the sase.sh publish runway and close epic bob-cli-vb
goal:
  The blog support added by epic bob-cli-vb works as its plan promised. Posts emit a
  real article:author URL. Every stale-term guard exempts frozen posts. The converter
  strips exactly the section numbers bob writes, and the fixture and publish recipes
  check the rendered post page, not just a successful build. Then the epic is closed.
proposed_by: bbugyi200.athena.bob-cli-vb.land
proposed_with: claude/opus
bead: bob-cli-vb
status: done
---

- **PARENT:**
  [202612/sase_sh_publish_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)
- **BEAD:**
  [bob-cli-vb](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vb/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-vb.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vb.land.md)
- **COMMITS:**
  - [27c8302](https://github.com/bobs-org/bob-cli--plans/commit/27c8302d671b66e9826ff14f6dedaff66faac228)
    — chore(plan): mark sase blog epic done

# Finish the sase.sh publish runway and close epic bob-cli-vb

## Context

Epic `bob-cli-vb` (plan `plan:202612/sase_sh_publish_runway.md`) built the sase.sh
publish runway for Bryan's SASE essay. All six phases are closed. The land agent checked
every commit against the plan:

- sase `ff35c784ee`, `6f34cbc354`, `08c03e8d80`, `ce234382f4`, and `cce669bd63`
- the vault note `~/bob/sase_blog_launch.md`

It also confirmed these on 2026-12-06:

- the live 301s and the GitHub topics are in place, and Discussions is off;
- the targeted sase tests pass (132 passed);
- a fresh `blog-preview --build-only` fire drill on `~/bob/sase_blog_contents.md` exits
  0 with 24 expected content blockers, no structural failures, and a clean checkout;
- nothing that landed since the epic started needs integrating. The other sase commits
  touch the commit and workspace code and test splits. bob-cli's album and gap work
  changes nothing that `tools/blog_import` reads.

The land agent found four gaps, listed below. All four are this epic's own unfinished
work, so they block the close. Fix them, then close the epic. The follow-up triage is
**already done**: bead note on `bob-cli-vb` and bob-cli-vd, bob-cli-ve, and +1 on
bob-cli-jn. Do not repeat it.

1. **Empty `article:author`.** `docs/overrides/main.html` loops over
   `page.meta.authors`. Those are author IDs (`"bryan"`), not resolved authors, so every
   post emits `<meta property="article:author" content="" />`. A scratch build of the
   fixture post confirmed this. Material's blog plugin puts resolved `Author` objects
   (`name`, `url`) on `page.authors` for posts. A scratch build with the fix below
   emitted `content="https://github.com/bbugyi200"`.
2. **Two stale-term guards were missed.** The plan's blog-ready phase asked for a
   `docs/blog/posts/` exemption in "any other guard that `rglob`s `docs/` for stale
   terms". Two guards still scan published posts:
   - `tests/test_gemini_active_surface_guard.py` (`_iter_scanned_files`, which forbids
     strings such as `gemini-cli`)
   - `tests/test_powerful_variables_landing.py::test_published_docs_do_not_restore_var_show`

   An essay that names the old Gemini CLI provider, or a URL like `.../gemini-cli`,
   would pass `just blog-publish` and then turn `just check` red on publish day.

3. **No check on the rendered page.** The plan's blog-import phase said to "verify that
   the rendered page has exactly one H1". Nothing checks the built HTML. That is why the
   author bug above shipped green: `blog-fixture-check` only requires the strict build
   to succeed.
4. **The section-number regex drifts from bob's grammar.** `tools/blog_import` uses
   `SECTION_NUMBER_RE = ^(?:(\d+)\.|(\d+\.\d+(?:\.\d+)*))\s+(.*)$`. bob's canonical
   prose grammar was consolidated into bob-cli `src/native/markdown/section_number.rs`
   while this epic ran. It is `^(\d{1,3}\.|\d{1,3}(?:\.\d{1,3})+\.?)(?:[ \t]+|$)`,
   stripped once. The difference causes two bugs:
   - The converter does not strip a `### 1.1. Title` token, which bob accepts, so the
     number leaks into the published heading.
   - The converter does strip `2024.` from `## 2024. Year in review`. bob's 1–3 digit
     limit treats `2024.` as prose, so the converter silently deletes Bryan's word. The
     word-token invariant cannot catch this, because `scaffolding_body` uses the same
     regex. This breaks bob-cli `decisions:prose-notes-are-owned-prose`: nothing may
     touch his words in transit.

**Where the work happens.** Everything except the closeout is in the **sase repo**:

- Open it with `/sase_repo` (`sase repo open sase -r "<why>"`) and work only in the
  printed path. Read the `AGENTS.md` it names.
- Before editing, read sase memory with `sase memory read <note> -p sase -r "<why>"`:
  `lint_and_test.md`, `docs_writing.md` (before touching `docs/overrides/`), and
  `tools.md` (before changing `tools/blog_import`).
- No sase memory note changes. No bob-cli source changes, and no edits to `Cargo.toml`
  or `CHANGELOG.md` in bob-cli or sase (bob-cli
  `decisions:bob-cli-releases-ride-a-daily-train`; sase uses release-please).
- The host finalizer commits and pushes the sase checkout (sase
  `decisions:host-owned-completion`). Every push to sase `master` deploys sase.sh, so
  leave the site deployable.
- Never edit `~/bob/sase_blog_contents.md` or any other vault prose. Reading it is fine.

## Step 1: Emit the real author URL

In `docs/overrides/main.html`, replace the `article:author` block with a loop over
resolved authors that skips authors with no URL:

```jinja
{% if is_article and page.authors %}
  {% for author in page.authors %}
    {% if author.url %}
<meta property="article:author" content="{{ author.url | e }}" />
    {% endif %}
  {% endfor %}
{% endif %}
```

Leave every other branch of the template unchanged. Step 3 guards this behavior.

## Step 2: Exempt published posts in the two missed guards

Follow the pattern the epic already used in `tests/test_agent_session_terminology.py`.
Each guard gets a `_FROZEN_POSTS_DIR = Path("docs/blog/posts")` constant and a
`_is_frozen_blog_post(relative: Path) -> bool` predicate
(`relative.parent == _FROZEN_POSTS_DIR and relative.suffix == ".md"`). Give the
predicate a docstring reason: published essays are dated records and keep the terms they
were written with.

- `tests/test_gemini_active_surface_guard.py`: skip frozen posts in
  `_iter_scanned_files` (compare paths relative to `_REPO_ROOT`). Extend the module
  docstring's out-of-scope sentence to list published blog posts.
- `tests/test_powerful_variables_landing.py`: skip frozen posts in
  `test_published_docs_do_not_restore_var_show`'s `docs/` loop.
- In each file, add a test whose name contains `blog`, for example
  `test_published_blog_posts_are_exempt_from_gemini_guard`. It asserts that
  `docs/blog/posts/essay.md` is exempt and that `docs/blog/index.md` is not.
- Add both test files to the pytest file list in `tools/blog_import` `_run_terminology`.
  It selects `-k blog`, so the new exemption tests run during `blog-publish`.

Also run `git grep -l 'rglob' -- tests | xargs grep -l '"docs"'` and confirm that no
other guard scans `docs/` for stale terms. The land agent's sweep found only these two.
`test_docs_heading_anchors.py` checks heading anchors and is correctness, not
terminology, so leave it alone.

## Step 3: Check the rendered post page

Add `verify_built_post(site_dir: Path, slug: str) -> list[str]` to `tools/blog_import`.
Use only the stdlib (`html.parser` or careful regexes). Add no MkDocs hooks or plugins.
It reads `site_dir/blog/posts/<slug>/index.html` and returns one human-readable error
per failed check:

- the page exists;
- it has exactly one `<h1` element;
- it has an `og:image:alt` meta tag with non-empty `content`;
- it has at least one `article:author` meta tag, and none of them has empty `content`.
  Every converted post sets `authors: [bryan]`;
- it renders the byline (Material's `md-author` markup);
- `site_dir/blog/index.html` links to `posts/<slug>/`.

Call it in three places, failing (non-zero exit, errors printed) on any error:

- `cmd_fixture_check`, after a successful strict build, on `tmp/site`. The fixture is
  known, so also assert two more things there:
  - the post page has rendered footnotes (`class="footnote"`);
  - `/blog/index.html` contains the preamble sentence ("Preamble paragraph that becomes
    the excerpt") but not the after-the-fold text ("Admonitions convert."). This proves
    the `<!-- more -->` excerpt works.
- `cmd_publish`, after `_run_mkdocs(repo, serve=False)` succeeds, on `repo/site`, before
  the deploy-artifact helper.
- `cmd_preview` with `--build-only`, after a successful build, on the temp tree. Report
  errors and make the exit status non-zero.

Tests in `tests/test_blog_import.py` use small saved HTML strings written under
`tmp_path`, never a real build:

- a good page passes;
- two H1s fail;
- an empty `article:author` fails, and so does a missing one;
- a missing `og:image:alt` fails;
- a post the index does not list fails.

Each failure test asserts its message.

## Step 4: Match bob's section-number grammar

In `tools/blog_import`, replace `SECTION_NUMBER_RE` so that it matches bob's canonical
token exactly. It needs:

- 1–3 digit parts;
- either `N.` or `N.N[.N…]` with an optional trailing `.`;
- then spaces or tabs, or end of line.

Strip exactly one token, as bob does. If stripping would leave an empty heading, keep
the line unchanged. `_heading_without_section_number` is shared by `transform_body` and
`scaffolding_body`, so the output and the word-token invariant both move together. Add
tests:

- `### 1.1. Title` → `### Title`;
- `## 2024. Year in review` is unchanged, and the word `2024` reaches the output;
- `## 1. 1.5 million users` → `## 1.5 million users` (only one token is stripped);
- `#### 1.1.1 Deep` still strips, as it does today.

The existing section-number test must still pass.

## Verification

Run everything from the sase checkout root:

1. `sase tool run test -- tests/test_blog_import.py tests/test_gemini_active_surface_guard.py tests/test_powerful_variables_landing.py tests/test_docs_deploy_artifact.py tests/test_blog_verify_live.py tests/test_docs_social_card.py tests/test_docs_urls.py tests/test_check_docs_tool.py tests/test_macro_terminology.py tests/test_agent_session_terminology.py tests/test_sase_turn_terminology.py`
   passes.
2. `just docs-check` passes. It builds strictly, checks URLs, and runs the fixture
   check, which now verifies the rendered page.
3. Fire drill: `just blog-preview ~/bob/sase_blog_contents.md --build-only` still exits
   0 with zero structural failures. Bryan's note has no `image:`, so the title-card path
   and the new page checks both run. Afterwards `git status` in the sase checkout shows
   only this plan's files. The vault stays read-only.
4. `sase tool run check` (never `just check-full`; sase
   `decisions:check-full-is-explicit`). Two failures are known to come from the
   environment in sase checkouts opened from bob-cli, and they also fail on a clean
   base:
   - `tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name`
     (stale `sase_core_rs` wheel; task bob-cli-vd)
   - `tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful`
     (Rich wraps long paths; task bob-cli-jn)

   Any other failure is yours to fix. If a new failure reproduces on a clean base (check
   with `git stash`), record it with `/sase_new_task`, naming `bob-cli-vb` as the
   source.

## Step 5 (final): Close epic bob-cli-vb

Do this in the same turn as the code above. It must not wait for this work's own commit,
push, or CI result.

1. Run `sase bead epic-symbols bob-cli-vb`. At planning time it printed
   `No --epic-symbol entries for bob-cli-vb.` If entries appear, resolve each symbol
   under the Symvision epic-whitelist policy (read sase `symvision.md`): wire it up,
   privatize it, add a non-test pragma, or delete it. Re-key a line only to a still-open
   bead that needs the exemption.
2. Close the epic. Use this note, adjusted only to match what you actually verified:

   ```bash
   sase bead close bob-cli-vb --note "Verified all six phases against plan:202612/sase_sh_publish_runway.md and sase commits ff35c784ee, 6f34cbc354, 08c03e8d80, ce234382f4, cce669bd63, plus the vault launch note (10 Blocked tasks behind sase_blog#^v1-draft). Live 301s and GitHub topics confirmed; Discussions off per polls=issues; memory edit limited to sase docs_writing.md per memory_frozen_essays. Landing fixes: posts now emit the resolved article:author URL; the Gemini-provider and sase-var-show guards exempt docs/blog/posts; blog_import verifies the rendered post (one H1, og:image:alt, non-empty article:author, byline, index link) in fixture-check, preview --build-only, and publish; section-number stripping now matches bob's 1-3 digit grammar (1.1. stripped, 2024. kept). Integration: no post-epic sase or bob-cli change needed integrating. Follow-ups: bob-cli-vd filed (stale core wheel in opened sase checkouts; vb.1/vb.2/vb.4 notes); bob-cli-jn +1 (publication-outcome path wrap; vb.3 #1); bob-cli-ve filed (TUI warmup GC flake; vb.3 #2); analytics token (vb.5 #3) declined as a task: it is the plan's own deferred human step — Bryan pastes the public Cloudflare site token, then extra.analytics.token is a one-line sase mkdocs.yml change. Remaining human steps: vault blockers (title/slug, TODOs, pseudo-footnotes), GitHub social-preview upload, type:poll issues, analytics token, slug choice, publish-day runbook."
   ```

   Never use `--force` merely to make the close succeed.

3. Run `just symvision` if a `symvision` recipe exists. bob-cli has none. In the sase
   checkout, Symvision runs inside `sase tool run check`'s lint stage, which you already
   ran. Report which applied.
4. Set `status: done` in the epic plan's frontmatter, replacing `status: wip`. The file
   is the PLAN path that `sase bead read bob-cli-vb -r "Need the plan file path"` prints
   (`plan:202612/sase_sh_publish_runway.md`).
5. `bob-cli-vb` has no `parent_bead`, so no parent needs closing.
