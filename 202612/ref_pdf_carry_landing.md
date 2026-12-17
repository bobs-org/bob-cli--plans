---
tier: tale
title: Keep carried files in reference intake and finish the PDF link landing
goal:
  Each new carried file ships with its PDF, every render gate rejects bad links in
  tests, and the saved files and previews match what readers can open.
size: medium
proposed_by: bbugyi200.apollo.bob-cli-10a.7.land
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-10a.7
status: done
---

- **PARENT:**
  [202612/ref_pdf_links_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_pdf_links_finish.md)
- **BEAD:**
  [bob-cli-10a.7](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10a/bob-cli-10a.7.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-10a.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10a.7.land.md)
- **COMMITS:**
  - [80b66db](https://github.com/bobs-org/bob-cli/commit/80b66db86477d5be4d04a1269ef76f6054882052)
    — fix(highlights): keep carried files in the ingest commit

# Keep carried files in reference intake and finish the PDF link landing

Finish and land bob-cli-10a.7 and its direct parent bob-cli-10a in one coding turn. The
four phases of the child are closed. The landing review found the gaps below on bob-cli
a680456e. The lander already removed the unused `dry_run_line` wrapper reintroduced by
81fe1996 and triaged the two follow-ups. Leave the working handler at bob-plugins
334b6dde, the live doctor cache and the existing link ladder in place.

Read both plans through `sase artifact read` with a reason. The scope comes from
`plan:202612/ref_pdf_links_finish.md` and `plan:202612/ref_pdf_local_links.md`. Keep the
final reviewer choices. Links open image files and reference PDFs. All eligible file
types can be carried. Carried Markdown stays indexable without checkbox warnings. Leave
memory and decision records untouched.

## 1. Prove and fix the intake commit boundary

Start with a regression in `tests/cli/highlights/ingest.rs` using `seed_synced_vault`
and `create_command`. In an isolated source repo link to a sibling Markdown file with an
embedded local PNG. Use a real collector or teach a fixture adapter to emit a real link
manifest. The current `create_fixture` only copies a PDF. Require nonempty carried
records with the expected bytes. Inspect `git show --format= --name-only` on the
**specific ingest commit** that adds the library PDF and reference note. Require both
new carried paths there and verify the peer can read the exact bytes after pulling.
Searching a range of commits or just calling `carried_paths_for_pdf` misses the bug.

Under `src/native/highlights_ref/`, `stamp.rs` installs carry before publishing the PDF.
Then `create.rs` writes the store and calls intake. In `intake.rs`, `file_unit` calls
`IntakeSession::pre_sync` before `ingest` adds the paths to its scoped set. The sync
cycle in `src/native/vault_sync.rs` stages everything with `git add -A .`. The lander
reproduced the split with real Pandoc, XeLaTeX, the checkout's debug binary, a temporary
Git vault and a local bare remote. For both inline create and `-k` followed by
`scan -i`, a vault commit took `extra.md`, `source.md` and `code.json`. The ingest
commit added only the PDF, reference note and parent.

Keep pending new copies and their new source and catalog out of that pre-sync commit.
Derive the exact relative paths from the validated store and matching PDF digest. Assert
that the new store files also join this ingest. Scope the exception to intake pre-sync
and these new paths, preserving normal sync, locks, preflight, pull, conflict handling,
unrelated changes, and tracked or reused files. A narrowly scoped exclusion for the
verified untracked files at the staging step is one approach. Treat filenames literally.
Preserve write-once installation, rollback and queue-on-hold. Cover a fresh `-k` then
`bob ref scan -i` with `tests/cli/highlights/scan_intake.rs` too. A copy already
committed by an independent sync must remain reusable. Preserve the existing handling of
previously synced source stores.

Follow decisions:references-are-ingested-at-birth,
decisions:reference-sources-are-preserved-write-once and
decisions:note-snapshots-freeze-the-print-source-set. Keep source identities stable per
decisions:reference-renames-keep-identity and decisions:reference-ids-follow-file-stems.

## 2. Make every render gate enforce the same rules

- In `link_gate.rs`, `gate_rendered_pdf` calls `gate_and_strip` directly and swallows
  errors. This bypasses `apply_gate` for article, collection, URL ingest, audiobook and
  podcast routes. Route real renders through the same fallible gate. Propagate failures
  before publication. In test builds a finding must fail the render and leave the
  fixture untouched. In production strip, warn and pass removed URLs to catalog
  filtering. Preserve the no-output dry run and the direct `kind=pdf` bypass. Update the
  current test that expects the article helper to strip even in test builds. Test
  production stripping separately through the lower-level strip function.
- In `classify_obsidian` and `is_in_vault_file`, validate vault-relative paths before
  lookup. A joined absolute path, a parent traversal, or a regular file reached through
  an escaping directory symlink currently passes the early `meta.is_file()` branch.
  Check canonical containment for the complete path and reject hidden targets. Keep
  in-vault symlinks, planned carry and audio paths, unique basenames, and other vaults
  working. For extensionless Markdown lookups, append `.md` even when the note name
  contains a dot (e.g. `notes/release.2` resolving to `notes/release.2.md`). A real
  render stripped that valid note and kept both `..%2Foutside%2Ftest.md` and
  `exit%2Ftest.md` through a directory symlink to the outside. Both the PDF and the
  saved catalog showed this. Add positive and negative fixtures for the shared render
  and doctor classifier.
- Extend the real local-link render tests in `create.rs` with a carried path and a
  matching reference. Use `assert_gate_clean` with positive minimums, check the specific
  carried URI, and require a positive `bob_ref` count. Keep HTTPS and live-vault
  assertions. Replace the short `[wrap](hello.md)` in the hostile fixture with a label
  long enough to wrap in the PDF. Prove the same target survives across the wrapped
  regions. A 35-word label on `extra.md` produced three annotations for one link in the
  lander's render.

## 3. Check the saved files and dry-run output

- The existing `ladder_records_every_outcome_with_warnings` checks a simulated
  collector, in-memory records and the input file. Exercise a real render through
  persistence. Reuse the intake fixture where practical. Check actual stderr for one
  `warning:` per distinct refused target with its repeat count. Hash the saved
  `source.md` against input bytes. Parse the on-disk `code.json` and check `links[]`
  against the final clickable URIs and `files[]` against every local outcome, including
  reasons. Use the existing real-render tool guards, and keep a deterministic intake
  regression runnable without TeX. This verifies
  decisions:code-copy-reads-render-time-catalog.
- Existing dotfiles and dot directories currently get the misleading reason `missing` in
  `local_links.rs` and `local_links/carry.rs`. Keep them unlinked with an explicit
  hidden-path reason, update the assertions that currently expect `Missing` and include
  the reason in warnings and the saved manifest.
- In `create.rs`, move the overwrite `files:` summary into human output. The current
  Markdown branch prints it before `overwrite/local.rs` chooses JSON. Add a local link
  to the Markdown book overwrite preview test in `tests/cli/highlights/book_birth.rs`
  and require the full `-d -j` stdout to parse. With a link to `extra.md`, the lander's
  JSON started with `files: 1 carried (19 B)` before the opening brace. A `-M`
  vault-note create reported `files: 1 in vault · 1 unlinked` but its overwrite preview
  omitted that line. Share the dry-run helper for human Markdown and plain-note
  overwrites, keep `writes: none` last, and check parity with create without rendering
  or copying assets.
- In `docs/highlights-create.md`, correct the installation order. Both `stamp.rs` and
  `overwrite/execute.rs` install carried files before the PDF, and publish the saved
  source after it. Keep documentation consistent with the tested behavior. Read the docs
  memory first.

## 4. Verify and close both epics in this turn

Use temporary vaults and local Git remotes only. The legacy PDF backfill is separate
under decisions:open-pdf-writes-are-coordinated. Leave Swift, release versions and
CHANGELOG alone per decisions:mac-capture-is-a-thin-client and
decisions:bob-cli-releases-ride-a-daily-train. Run the focused tests, then `just check`
and `just docs-check`. Do not run `just check-full`.

1. Recheck bob-cli-10a.7 and its four closed phases, their notes, the linked plan, and
   changes since a680456e and bob-plugins 334b6dde. Handle new drift. Run
   `sase bead epic-symbols bob-cli-10a.7`. Wire, privatize, give a justified non-test
   pragma to, or remove every listed symbol. Re-key an exemption only to an open later
   bead that still needs it. Recheck until clear.
2. Close normally with `sase bead close bob-cli-10a.7 --note "<verification>"`. Include
   actual test results, the intake commit proof, gate and dry-run fixes, integration
   removal of the 81fe1996 wrapper, and both triage outcomes from the epic note. Phase
   1's tracked bob-emoji report was corroborated on bob-cli-cd. Phase 4's 890 dead links
   in 167 of 704 PDFs led to bob-cli-10j for a separate approval-gated backfill. Run
   `just symvision` if available. Use the SASE repo skill to open plans and set only
   `status: done` in `202612/ref_pdf_links_finish.md` frontmatter.
3. Run `sase bead read bob-cli-10a.7 -r "Need the parent link"`. The parent is the plan
   bead bob-cli-10a. Read it and its previous landing notes, all descendants (10a.1
   through 10a.7 and 10a.7.1 through 10a.7.4, plus any new descendants) and every note
   via `sase bead read` with a reason. Check both linked plans again via audited
   artifact reads. Confirm every required descendant is done, the child plan is marked
   done, the parent plan is ready, the reviewer decisions hold, and post-child drift is
   integrated. Check the prior triage in parent note 3 and each blocker in note 4.
4. If complete, run `sase bead epic-symbols bob-cli-10a`, clear entries using the same
   rules, then `sase bead close bob-cli-10a --note "<what you rechecked>"`. Run
   `just symvision` if available and set `status: done` in the linked
   `202612/ref_pdf_local_links.md` frontmatter. The parent currently has no ancestor. If
   the link changed, repeat these readiness checks for direct plan ancestors. For a
   phase parent verify its required work, close only that phase and leave its epic to
   the waiting lander. At the first incomplete or ambiguous parent record a blocker note
   there and report it.

Never use force to advance a successful landing. Resolve any close refusal at its
source. Finish this closeout with the final code before its commit, push or CI. Use the
SASE final skill last. Bryan's post-landing Mac click check stays separate.
