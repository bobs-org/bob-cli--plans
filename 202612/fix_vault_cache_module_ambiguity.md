---
tier: tale
title: Remove the orphaned vault_cache/mod.rs that breaks the build
goal:
  master compiles again so `just install` succeeds, with no change to the live vault
  cache.
size: small
proposed_by: bbugyi200.athena.1jb
proposed_with: claude/opus
status: done
---

- **AGENTS:**
  - [bbugyi200.athena.1jb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jb.md)
- **COMMITS:**
  - [b8cdc3c](https://github.com/bobs-org/bob-cli/commit/b8cdc3c9eb006b43e167c08d30c1f8a664516e6b)
    — fix(native): remove orphaned vault_cache/mod.rs that broke the build

# Fix `just install`: remove the orphaned `src/native/vault_cache/mod.rs`

## Problem

`just install` (and every CI job on `master`) fails to compile `bob-obsidian`:

```
error[E0761]: file for module `vault_cache` found at both
  "src/native/vault_cache.rs" and "src/native/vault_cache/mod.rs"
   --> src/native.rs:177:1
177 | pub(crate) mod vault_cache;
```

Rust allows a module to live in `foo.rs` or `foo/mod.rs`, never both. Both files are
tracked at `master` HEAD (`f68df800`), so this is a broken tree, not a stale local
checkout.

## Root cause (verified)

1. `src/native/vault_cache.rs` is the real shared vault fact cache. It was added in
   `4585fac7` (`feat(cache): add shared vault fact cache core`) and changed through
   `35522a4e`. Every caller uses its API: `CacheError`, `load_namespace_lenient`,
   `load_namespace_lenient_read_only`, `load_namespace_captured`, `inventory`, and
   `markdown_file`. The callers are `dataview/tasks/index.rs`, `stats/index.rs`,
   `task_status_hooks/facts.rs`, `ref_library/facts.rs`, `ref_tasks/facts.rs`,
   `projects/facts.rs`, `notebooks/snapshot.rs`, `gmail/list.rs`,
   `collect_done/pair.rs`, `capture_links.rs`, and `capture_dependency_tasks.rs`.
2. `src/native/vault_cache/mod.rs` (993 lines) is a different, abandoned draft of the
   same cache. Its API is `InventoryEntry`, `collect_inventory`, `FileFingerprint`,
   `BuildIdentity`, `NamespaceOutcome`, and so on. It defines none of the symbols the
   callers use (`CacheError` has 0 hits in it). It also matches no historical version of
   `vault_cache.rs`. Nothing references it.
3. It got onto `master` by accident in `855d084f`
   (`feat(native): add shared vault cache module`, bead `bob-cli-t2.11`). That commit
   contains only this one file. Bead `bob-cli-t2.11` is a Bob Mac Capture phase (Mac
   idle ribbon rings) with no bob-cli source work. Its note #2, written about a minute
   before the commit, says the bob-cli workspace held a "pre-existing
   src/native/vault_cache/ [that] remains untracked". The turn-end commit swept that
   stray untracked file into a bob-cli commit and pushed it to `master` without a build.
4. CI confirms the break starts at `855d084f`. From that run on, `package` fails, and
   the `fmt` step fails with "failed to resolve mod `vault_cache`: file for module found
   at both ...". The previous run (`612f1f4f`) had `package: success`.

The planner checked the fix: a `git archive HEAD` copy with only
`src/native/vault_cache/mod.rs` removed passes `cargo check --locked --all-targets`
cleanly. No commit after `855d084f` depends on the orphan, and no second compile error
is hidden behind this one.

## Change

1. Delete the orphan and its now-empty directory:
   `git rm src/native/vault_cache/mod.rs`. Afterwards `src/native/vault_cache/` must not
   exist; remove any leftover untracked files in it only after confirming they are the
   same orphan.
2. Do not edit `src/native/vault_cache.rs`, `src/native.rs`, or any caller.
   `pub(crate) mod vault_cache;` correctly resolves to `vault_cache.rs` once the
   ambiguity is gone.
3. Do not port anything from the deleted draft. It is an abandoned parallel design, not
   unmerged work on the live cache.
4. Per `decisions:bob-cli-releases-ride-a-daily-train`, do not touch `Cargo.toml`
   versions or `CHANGELOG.md`. This is a plain `fix(...)` commit with no contract break,
   so no `!`.

## Verification

Run these from the repo root and report the real results:

- `cargo build --locked` succeeds. This is the same compile `just install` performs.
- `cargo check --locked --all-targets` succeeds, so tests and benches compile too.
- `cargo fmt --check` no longer reports the `vault_cache` module ambiguity. CI's `fmt`
  step failed only on that error.
- `just install-smoke` succeeds (`cargo install --path . --locked` into a temp root,
  then `bob --help` smoke). This is the closest check to the failing `just install` that
  does not overwrite the host's installed `bob`.

After pushing, watch the exact-SHA `master` CI run with `/sase_monitor`. Expect
`package` to go green and the E0761 / `fmt` failure to disappear from every job.

## Out of scope (pre-existing, do not chase here)

CI was already red before `855d084f`, for unrelated reasons visible in run `46970661445`
@ `612f1f4f`:

- `lint`: a clippy `result_large_err` on
  `(GoogleError, gmail::sync::file::AttemptPlan)`.
- `test`: about 19 unit-test failures in `native::highlights_ref::create::meet_route`,
  `pomodoro_themes`, `prose::convert::inline`, `prose::relocate`, and `relation_labels`.

Those jobs may stay red after this fix. Report them as pre-existing rather than as
regressions, and do not widen this change to fix them.

The process gap also stays out of scope: a turn-end commit can sweep an unrelated
untracked file into a repo the agent never worked in. That lives in SASE tooling, not
bob-cli.
