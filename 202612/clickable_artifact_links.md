---
tier: tale
size: medium
title: Every hostable artifact in a Links table is a clickable hyperlink
goal:
  The Artifact cell of every managed Links / Referenced By table that SASE renders (plan
  and research Markdown, companion pages, bead pages, and `sase artifact doctor --fix`
  rebuilds) links to that artifact's hosted page whenever one exists. Plans, research
  and other sidecar documents, beads, agents, and stitches all get a link. The same rows
  render the same bytes from any workspace or machine.
decisions:
  backfill:
    ask:
      Should the coder also rewrite bob-cli's existing plain-text Links tables in this
      change?
    choices:
      human:
        Bryan runs the fixed `doctor --fix` per project after reinstall; old tables stay
        plain till then
      coder:
        Coder runs only the Links rebuild from its dev checkout on bob-cli sidecars;
        host commits it
    default: human
    why: Writing live sidecars from an unreleased build is this plan's riskiest step
    answer: coder
  sidecar_branch:
    ask: Should sidecar document links always use GitHub's `HEAD` default-branch alias?
    choices:
      head:
        Same bytes from every checkout; already-linked research URLs change once to
        blob/HEAD
      local:
        Keeps today's blob/main URLs where cloned, but tables flip between branches by
        checkout
    default: head
    why: Checkout-dependent output caused this bug; both URLs open the same file
    answer: head
  foreign_agents:
    ask:
      Should agent refs owned by another machine (e.g. athena agents on apollo) link to
      their pages?
    choices:
      link:
        Every machine renders the same agent links; adds a small agent-identity resolver
        change
      plain:
        Smaller change, but agent rows keep flipping between link and text by rendering
        machine
    default: link
    why:
      Referenced By rows are mostly agents from both machines; the shared sidecar has
      both
    answer: link
proposed_by: bbugyi200.apollo.j6
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-15 15:50:39
status: wip
---

# Plan: Every hostable artifact in a Links table is a clickable hyperlink

Vault task: `sase.md#^artifact-links-are-hyperlinks`. The attached screenshot shows
`plan:202612/req_birth_minutes.md` on GitHub. Its Links row
`derives-from | research:202612/req_birth_minutes/req_birth_minutes__final.md` is plain
text. The PROMPT and BEAD lines above it are links.

## Where the work happens

All code changes are in the **sase** repository, which is a different SASE project from
the one this plan was filed in. Open it with `sase repo open sase -r "<why>"`, work only
in the printed path, and read its `AGENTS.md` first. Verification, lint, and docs rules
are sase's (`sase memory read lint_and_test.md docs_writing.md` from inside that
checkout). There is **no sase-core (Rust) change**: hosted-URL resolution already lives
in Python (`src/sase/sdd/hosted_links.py`) because it depends on git remotes,
checked-out branches, and sidecar config. sase's `decisions:rust-core-required` keeps
filesystem and process side effects out of the deterministic core, and its
`decisions:global-install-is-human-only` means the coder never runs `just install`.

## Root cause (verified against the installed build)

1. **Research and other sidecar documents link only if the rendering checkout has cloned
   that sidecar.** `_artifact_link_projection._document_url` calls
   `store.repo_root_for_kind("research")` and then asks the local clone for its branch
   and `origin`. In bob-cli the research sidecar is cloned in only 3 of 26 workspaces.
   `sase plan propose` renders a plan's Links table through
   `artifact_link_inlet.publish_plan_artifact_link_inlet` →
   `preview_artifact_link_projection_file`, using the proposer's workspace store. Most
   proposers therefore write the research row as plain text. The store already records
   the remote
   (`sidecar_remote_urls["research"] = git@github.com:bobs-org/bob-cli--research.git`),
   but nothing uses it. After the link-event cutover, Markdown tables are not
   re-rendered automatically, so the plain text is permanent. Of the 24 bob-cli plans
   with a Links block, the older ones show `[research:…][1]` links and the recent ones
   show plain text. It depends on where they were proposed.
2. **Stitch refs never link in document tables.** `_artifact_url` passes the whole
   `bob-cli@<sha>` value to `commit_url`, and `github_commit_url` rejects it. Bead pages
   handle stitches but ignore `<repo>` and always use the primary repo.
3. **Four copies of the ref→URL mapping have drifted apart.** They are
   `_artifact_link_projection._artifact_url`, `bead_pages/rendering._url_for_ref` (no
   research/document kinds), `bead_pages/rendering_identity._reference_url` (References
   section), and `artifact_cli/_link_health_projections.rebuild_existing_projections`,
   which writes `"link_targets": {}`. So **`sase artifact doctor --fix` removes every
   existing hyperlink**, including the plan and bead links that work today.
4. **Foreign-machine agents never link.** `HostedLinkResolver.agent_url` →
   `normalize_owned_agent_name` raises for `bbugyi200.athena.*` names on apollo
   ("belongs to known foreign owner root"). The bob-cli agents sidecar still holds 1321
   athena `sessions/` pages.

Measured in bob-cli's live link index: `research` 2351 rows, `stitch` 5406, `file` 1766,
`plan`/`bead`/`agent` the rest. Today only plan, bead, and same-machine agent refs
resolve reliably.

## Design

### One resolver method: `HostedLinkResolver.artifact_url(ref) -> str | None`

Put the dispatch in a **new module** (for example
`src/sase/sdd/hosted_artifact_links.py`; `hosted_links.py` is already 600 lines, so keep
it under the `toobig` gate). Expose it as a method on `HostedLinkResolver` so every
renderer goes through one call. Like the rest of the resolver, it never raises (re-raise
`TimeoutError` only), memoizes per resolver instance, and returns `None` instead of
guessing. Parse the ref with `sase.artifact_ref_operations.parse_artifact_ref`, the same
Rust-backed parser `_reference_url` already uses. Then dispatch on `kind_type` / `kind`:

| Ref                                         | URL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plan:<path>`                               | existing `plan_url` (unchanged)                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| other `document` kinds that are an SDD role | **sidecar storage:** `github_blob_url(store.remote_url_for_kind(kind), provider=store.provider, branch=<see decision>, path=<path relative to the role's repo root>)`. This needs no local clone. **In-tree storage:** today's local-checkout resolution, with the path made relative to the repo root (`kind_root(kind) / path` relative to `repo_root_for_kind(kind)`; today's code drops the `sdd_dir/<kind>` prefix). A kind that is not a recorded role (for example `job:`) → `None`. |
| `bead:<id>`                                 | existing `bead_url`                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `agent:<name>`                              | existing `agent_url`, plus foreign owners (see below)                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `stitch:<repo>@<sha>` (and `commit:` alias) | `commit_url_for_repository(<checkout of repo>, sha)`. `<repo>` resolves through the same inventory that `@stitch` prompt resolution uses (`repository_for_ref` over `launch_artifact_ref_context(is_home_mode=False)`, built once per resolver). An unknown repo → `None`. A bare `<sha>` → the primary root.                                                                                                                                                                               |
| `file:`, `patch:`, `goal:`, `job:`, unknown | `None`. These have no hosted page. Explicit file snapshots live only in the local artifact store.                                                                                                                                                                                                                                                                                                                                                                                           |

Drop any `#fragment` before resolving. Keep `blob_url_for_repository`, `plan_url`,
`bead_url`, `agent_url`, and `commit_url` as they are, because other callers use them.

> [!decision] sidecar_branch = head The branch for sidecar document kinds (every
> recorded SDD role except `plans`, which keeps `plan_url`) is always the literal
> `HEAD`, which GitHub serves as the default branch. Do not read the local clone. A unit
> test asserts that a store with the research clone present and a store with it absent
> render byte-identical rows.

> [!decision] sidecar_branch = local Use `resolve_hosted_branch(<role clone>)` when that
> clone exists, and `HEAD` only when it does not. The test instead asserts that the
> absent-clone case renders a `blob/HEAD` link and the present-clone case keeps
> `blob/<branch>`.

> [!decision] foreign_agents = link When `normalize_owned_agent_name` rejects a name
> because it sits under a **known foreign owner root** (`known_owner_roots(snapshot)`),
> build the page path for that owner instead of returning `None`. Parse the owner
> `username.machine` from the root, and compute the candidates with the existing helpers
> (`agent_session_page_path`, `legacy_agent_family_redirect_path`, and
> `agent_link_target(name, <foreign owner>, snapshot)`). Use the first candidate that
> exists in the local agents-sidecar clone, in the same order as today's local-agent
> logic. With no candidate, fall back to the `agent_link_target` path. Names under an
> _unknown_ root still return `None`. Keep this inside the resolver or a small helper.
> Do not loosen `normalize_owned_agent_name` itself, because launch guards depend on it.

> [!decision] foreign_agents = plain Leave `agent_url` unchanged. Note the remaining gap
> in the docs sentence below.

### Route every renderer through it

1. `src/sase/sdd/_artifact_link_projection.py`: `_project_row` uses
   `resolver.artifact_url(other)`. Delete `_artifact_url` and `_document_url`. Expose
   the curated-table builder (the curated `_table_rows_for_origins` + `_links_table`) as
   a small public helper, for example
   `links_table_for(artifact_id, rows, *, store, resolver, automatic_count)`, so doctor
   can reuse it.
2. `src/sase/sdd/_artifact_link_markdown_conflict_resolver.py`: add
   `artifact_url(...) -> None` to `_NullHostedLinkResolver`.
3. `src/sase/bead_pages/rendering.py`: `_url_for_ref` calls `artifact_url` when the
   resolver has one. This fixes research/document rows on bead pages and repo-aware
   stitches. Update the `PlanLinkResolver` protocol and test doubles as needed.
4. `src/sase/bead_pages/rendering_identity.py`: `_reference_url` (the References
   section) uses `artifact_url` when available, keeping its escape-to-plain-text
   fallback.
5. `src/sase/artifact_cli/_link_health_projections.py`: `rebuild_existing_projections`
   builds its table with the shared helper and `hosted_link_resolver(store.sdd_store)`
   (null resolver when `sdd_store` is `None`). That gives the same rows, sort order,
   50-row cap, and URLs as the live renderer. It still only upserts the **Links** block,
   and only in documents that already have one. It must **not** start adding Referenced
   By blocks. Pass the automatic-row count for the "Plus N automatic references" pointer
   only when the document already has a Referenced By block, and `0` otherwise. Keep its
   unmatched-marker and `safety_body` guards unchanged.

### Docs and help

- `docs/reference/artifact-links.md` → **Rendering**: add a short paragraph. The
  Artifact cell links to the hosted page for plans, research and other sidecar
  documents, beads, agents, and stitches (as commits). `file:`, Patch, goal, and job
  refs have no hosted page and stay plain text. `sase artifact doctor --fix` re-renders
  existing Links tables with those links. Follow sase's `docs_writing.md`.
- `sase artifact doctor -h`: make the `--fix` description say that it re-renders
  existing Links tables, including their hyperlinks, from durable rows. Read sase's
  `cli_rules.md` before touching CLI help.

> [!decision] backfill = coder After `sase tool run check` passes, open bob-cli's plans
> and research sidecars with `sase repo open plans` / `sase repo open research` from the
> bob-cli workspace, and run **only** `rebuild_existing_projections` through the opened
> sase checkout's venv Python against that project's link store. Do not run the rest of
> `doctor --fix`. Check that `git diff` in each sidecar touches only
> `<!-- sase:links:start -->` … `end` regions, and declare both repos for host commit.
> Stop and report instead if anything outside the managed blocks changes.

> [!decision] backfill = human Add no backfill step. The final response tells Bryan to
> run `sase artifact doctor --fix` in each project (bob-cli, sase) after reinstalling
> sase, and to commit the sidecar changes it writes.

## Tests (in the sase repo)

- `tests/sdd/test_hosted_links.py` (or a sibling file for the new module), covering
  `artifact_url` per kind:
  - research with the sidecar **not** cloned → a GitHub blob URL built from the recorded
    remote;
  - the clone-present/absent case per the `sidecar_branch` decision;
  - an in-tree store's document path includes the `sdd_dir/<kind>` prefix;
  - `stitch:<repo>@<sha>` for the primary repo, an unknown repo (`None`), and a bare
    sha;
  - `file:explicit:…`, `job:…`, and malformed refs → `None` without raising;
  - per `foreign_agents`, a foreign-owner agent name.
- `tests/sdd/test_artifact_link_projection.py`: a `derives-from research:…` row renders
  as a reference-style link in the Links block when the research sidecar is not cloned.
  A stitch row in Referenced By renders as a commit link.
- `tests/main/test_artifact_cli_link_health_stale_tables.py` (or a new doctor test):
  `--fix` keeps and adds link targets, never adds a Referenced By block to a document
  without one, and still refuses to touch unmanaged prose.
- Bead page tests (`tests/test_bead/test_bead_pages_links.py`, golden
  `tests/test_bead/golden/bead_pages/linked_rows.txt`): research rows link, and a stitch
  uses its own repo. Update goldens only where the new links are intended.

Run `just fix` (or `just fmt`), then `sase tool run check` from the sase checkout. Do
not run `check-full` (sase's `decisions:check-full-is-explicit`). Check symvision for
the deleted `_artifact_url` / `_document_url` helpers.

## Out of scope

- Hosting `file:explicit:` snapshots (1766 bob-cli rows). They have no hosted copy, and
  linking to the snapshot's source file would point at content that may have changed
  since. This would need a separate publish feature. Mention it in the final response as
  a possible follow-up rather than building it.
- Re-rendering tables automatically on every link event, and adding Referenced By blocks
  to documents that do not have one.
- Any change to the Rust `links_block_*` renderers. They already render `link_targets`
  as reference-style links.

## Done when

- A fresh `sase plan propose` with a `links:` entry pointing at a `research:` ref
  renders a clickable research link from a workspace that has not cloned the research
  sidecar (covered by a unit test of the inlet/projection path).
- `sase artifact doctor --fix` on a document with plan, bead, research, and stitch rows
  leaves every one of them linked.
- `sase tool run check` passes in the sase checkout, and the docs paragraph and `--fix`
  help are updated.
