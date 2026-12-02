---
tier: tale
title:
  Fix the master build break from c4ae66b4 and land the Go To phase's never-run tests
goal:
  '`just install`, `just lint`, and `just test` pass on master again, with the Work Log
  `\` alias resolved one way.'
size: small
decisions:
  work_log_backslash:
    ask:
      Should a typed `\` in Work Log text alias to `%` where the grammar-41 directive
      menu opens (drop the c4ae66b4 guard)?
    choices:
      alias:
        'Drop the guard: `x foo \` becomes `x foo %`; revert c4ae66b4''s three
        stays-literal sentences'
      literal:
        Keep the guard; move the Work Log test rows back to literal and regenerate the
        CLI reference
    default: alias
    why:
      Grammar 41 opens the `%` menu on Work Log entries for `%c`; the guard chased a
      stale test
    answer: alias
  memory_capture_alias_glossary:
    ask:
      Under the alias branch, drop the now-false Work Log sentence from
      glossary:capture-alias?
    memory:
      - glossary:capture-alias
    default: true
    corrects: A backslash typed in Work Log text stays literal.
    answer: true
proposed_by: bbugyi200.apollo.h6
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-02 11:28:10
status: wip
---

# Fix the master build break from c4ae66b4 and land the Go To phase's never-run tests

## Problem

`just install` (and every `cargo build`, `cargo test`, and CI job) fails on master since
`c4ae66b4 feat(capture): adopt backslash Go To syntax`:

```
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
```

The test-cfg build also fails at `draft.rs:1097` / `draft.rs:1100` (inside the
`#[cfg(test)]` `parse_capture_text_with_options`).

## Root cause

- `c4ae66b4` added whole-draft Go To refusals to `draft.rs` that call
  `note_goto_query_token` / `task_goto_query_token` (both `pub(super)` in
  `src/native/capture_language/tokens.rs`).
- `draft.rs` has not imported `super::tokens` since `36c48075` (2026-10-31) removed the
  then-unused `use super::tokens::*;`.
- `draft.rs` glob-imports `super::item::*` and `super::editor_parse::*`, and those
  modules do `use super::tokens::*;`. But those are private imports, so the globs do not
  re-export the names into `draft.rs`. The neighbouring `note_goto_picker_error` /
  `task_goto_picker_error` calls resolve only because they are real `pub(super)` items
  in `markers.rs`.
- `c4ae66b4` was never compiled before it landed. Its own validation monitor
  (`bob-cli-sz.1--mon-0`) is hitting this same error now. As a result, the tests touched
  by the bob-cli-sz.1 Go To commits (`a5d1823b`, `c4ae66b4`) have never run.

A trial in a scratch worktree confirmed the full picture. Applying only the import fix
leaves exactly these failures, all fixed by the steps below:

1. `capture_language::tests::rewrite::rewrite_draft_expands_backslash_directive_alias`
   (`"x foo \\"`: got `None`, wanted `ExpandSigilAlias`).
2. `capture_language::tests::alias_tip::sigil_alias_tip_proves_each_positive_row`
   (`"x foo %": no tip`).
3. `tests/cli`
   `capture::rewrite::capture_rewrite_json_stamps_the_alias_on_forward_sigil_aliases`
   (row `"#"`: `rule` is `null`).
4. `tests/cli` `docs_reference::cli_reference_is_current`
   (`docs/reference/cli/capture-rewrite.md` drifted).

Failures 1 and 2 are a semantic merge conflict between two agents' commits that landed
five minutes apart:

- `54a01d9b` (a tasks fix with drive-by test rebaselines) moved `x foo \`, `x\n- 1 \`,
  `x=25 \`, and `x \` into the "expands" list and `x foo %` into the positive tip list.
  It also documented on `expand_directive_alias`: "Close and past Work Log entries alias
  because `%c` nests under those entries."
- `c4ae66b4` (authored on an older base) added
  `if super::cursor_in_close_log_text(raw_text, cursor) { return None; }` to
  `expand_directive_alias`. It did this to satisfy the old literal expectation that the
  epic note on `bob-cli-sz` flagged. It also wrote "Work Log text keeps a typed
  backslash literal" into the `capture-rewrite` help, `docs/capture.md`, and the
  `glossary:capture-alias` strand.
- The merged `rewrite.rs` now contradicts itself: the doc comment says Work Log entries
  alias, and the line right after it returns `None` for them.
- Current behaviour: `bob capture-complete -c 7 -- 'x foo %'` opens the directive menu
  (`%c`, `%n`, `%t`), because `completion_field_at_with` routes Work Log text to
  `close_log_directive_field_at` ("Grammar 41 still offers `%` directives there so `%c`
  can nest under an entry").

Failure 3 is a typo in `a5d1823b`. It moved the item-start hash alias key from `\` to
`/` but changed the test draft to `"#"` instead of `"/"`. Correcting the row exposes a
latent debug-build panic. `bob capture-rewrite -c 1 -- '/'` gives "attempt to subtract
with overflow" at `rewrite.rs:424`: `bullet_sigil_may_need_notebook_policy` evaluates
`raw_text.as_bytes().get(cursor - 2)` with `cursor == 1`. Release and `local-install`
builds wrap and get `None`, so installed binaries are unaffected. Debug and test builds
panic.

Failure 4 comes from `c4ae66b4`'s help-text edit; its `just docs-gen` never ran.

## Coordination

- The `bob-cli-sz.1` phase bead is still IN_PROGRESS. Its monitor will hand this compile
  failure back to that agent, which may push its own fix first.
- Before editing, `git pull --rebase` onto the latest master.
- If master already compiles or already contains any step below, verify it instead of
  duplicating it.
- Make sure the final tree follows the reviewer's `work_log_backslash` choice, even if
  an upstream fix chose differently.
- Do not close or update `bob-cli-sz.1`.

## Governing decisions

- `decisions:bob-cli-releases-ride-a-daily-train`
  - Do not touch the `Cargo.toml` version or `CHANGELOG.md`.
  - Use a plain `fix(capture):` commit with no `!`. `c4ae66b4` never compiled, so no
    shipped CLI or JSON contract changes. Under `alias`, rewrite behaviour matches the
    last compiled master (`54a01d9b`).
- `decisions:mac-capture-is-a-thin-client`
  - Bob Mac Capture takes `\` → `%` from `bob capture-rewrite`, so it needs no change
    under either branch.

## Steps

### 1. Restore the missing import (the `just install` fix)

In `src/native/capture_language/draft.rs`, add this right after `use super::model::*;`:

```rust
use super::tokens::{note_goto_query_token, task_goto_query_token};
```

- Use explicit names, not a re-added `tokens::*` glob.
- Both names are used by the non-test fn (`parse_capture_item_members`) and the
  `#[cfg(test)]` fn, so `-D unused` stays quiet in both builds.
- Do not move or remove the refusal blocks themselves. `parse_capture_item_members`
  needs them ahead of `claim_notebook_members`. `item.rs::parse_capture_item` keeps its
  own copy for the singleton path.

### 2. Resolve the Work Log `\` conflict per `work_log_backslash`

> [!decision] work_log_backslash = alias
>
> - `src/native/capture_language/rewrite.rs` `expand_directive_alias`: delete the
>   three-line `if super::cursor_in_close_log_text(raw_text, cursor) { return None; }`
>   guard. The existing doc comment already states the alias behaviour; keep it.
>   `cursor_in_close_log_text` stays in use elsewhere, so no dead code results.
> - `src/native/capture_rewrite.rs` (help text near line 206): revert `c4ae66b4`'s hunk.
>   Drop "Work Log text keeps a typed backslash literal." and restore
>   `stays literal. For example, 'Buy milk \\' becomes 'Buy milk %'. For example, '@cash,' \`.
> - `docs/capture.md` (around line 10556): revert `c4ae66b4`'s hunk to
>   ``hash positions such as `=/` and `[[cash/` remain literal. A backslash typed`` /
>   `in front of existing title text remains a literal capture escape; a second`.
> - `git show c4ae66b4 -- src/native/capture_rewrite.rs docs/capture.md | git apply -R`
>   does both reverts cleanly on current master.
> - Keep `54a01d9b`'s rows in `tests/rewrite.rs` and `tests/alias_tip.rs` unchanged.
> - If `memory_capture_alias_glossary` is accepted: delete "A backslash typed in Work
>   Log text stays literal." from `sase/memory/glossary/capture-alias.md`, leaving the
>   bullet ending at "Those are picker actions, not sigil aliases.". Then run
>   `sase memory init`.
> - The scratch trial verified this branch: full `just test` green apart from the
>   untouched out-of-scope items below, plus `just fmt` and `just lint` clean.

> [!decision] work_log_backslash = literal
>
> - Keep the guard.
> - `src/native/capture_language/tests/rewrite.rs`:
>   - Remove `("x foo \\", "x foo %")`, `("x\n- 1 \\", "x\n- 1 %")`,
>     `("x=25 \\", "x=25 %")`, and `("x \\", "x %")` from
>     `rewrite_draft_expands_backslash_directive_alias`.
>   - Add `"x foo \\"`, `"x\n- 1 \\"`, `"x=25 \\"`, and `"x \\"` back to
>     `rewrite_draft_leaves_backslash_directive_alias_literal`.
> - `src/native/capture_language/tests/alias_tip.rs`:
>   - Remove the `"x foo %"` `AliasId::DirectiveMenu` row from
>     `sigil_alias_tip_proves_each_positive_row`.
>   - Add `("x foo %", 7)` back to
>     `sigil_alias_tip_stays_silent_for_the_negative_corpus`.
> - `rewrite.rs` doc comment on `expand_directive_alias`: replace "Close and past Work
>   Log entries alias because `%c` nests under those entries." with a sentence saying
>   Work Log text keeps `\` literal even where `%c` could nest (type `%` directly
>   there).
> - Run `just docs-gen` so `docs/reference/cli/capture-rewrite.md` picks up the help
>   sentence `c4ae66b4` added.
> - No memory edit: the glossary sentence is already correct.

### 3. Fix the `a5d1823b` CLI test typo

In `tests/cli/capture/rewrite.rs`, inside
`capture_rewrite_json_stamps_the_alias_on_forward_sigil_aliases`, change
`("#", "hash_item_start", "/", "#"),` to `("/", "hash_item_start", "/", "#"),`. The
draft must be the typed key `/`; a draft of `#` has nothing to alias.

### 4. Fix the `cursor == 1` underflow in `bullet_sigil_may_need_notebook_policy`

In `src/native/capture_language/rewrite.rs`, replace
`raw_text.as_bytes().get(cursor - 2) == Some(&b'/')` with a non-underflowing form:

```rust
if sigil == b'/'
    && cursor
        .checked_sub(2)
        .and_then(|index| raw_text.as_bytes().get(index))
        == Some(&b'/')
{
    return false;
}
```

Add a regression row `("/", 1)` to the negative list in
`slash_alias_notebook_preflight_only_fires_at_first_level_bullets`
(`src/native/capture_language/tests/rewrite.rs`). A lone item-start `/` must not gate
the notebook read, and must not panic.

## Verification

Run on Linux, in order:

1. `cargo check --lib --tests`
2. `cargo test --lib -- capture_language::tests::rewrite capture_language::tests::alias_tip capture_language::tests::goto capture_language::tests::note_goto capture_language::tests::caret_goto capture_language::tests::completion capture_language::tests::move_bullet`
3. `cargo test --test cli -- capture::rewrite capture::task_goto capture::note_goto capture::caret_goto docs_reference`
4. `bob capture-rewrite -c 1 -f json -- '/'` from a debug build
   (`cargo run -q -- capture-rewrite ...`) returns `expand_sigil_alias` /
   `hash_item_start`, with no panic.
5. Under `alias`, `cargo run -q -- capture-rewrite -c 7 -f json -- 'x foo \'` returns
   text `x foo %`. Under `literal` it returns `changed: false`.
6. `just fmt`, `just lint`, and `just test` (the canonical CI gates) all pass.
7. `just install-smoke` passes. It runs `cargo install --path . --locked` into a
   temporary root, which is the step `just install` failed on, and runs `--help` smoke
   checks. Do not run `just install` itself; that overwrites the machine's installed
   `bob`.
8. After the commit lands, watch the exact-SHA push CI run with `/sase_monitor`.
   - `lint`, `package`, and `test (macos-latest)` (including "Lint macOS-only targets",
     which cannot run on Linux) should go green.
   - `test (ubuntu-latest)` may still show only the pre-existing pandoc failures listed
     under Out of scope. Report them; do not fix them here.

## Out of scope (pre-existing, not caused or fixed here)

- `native::highlights_ref::create::meet_route::tests::*` fail on push CI with "pandoc
  command not found". `ci.yml` installs pandoc only for full runs (they pass locally).
  They also failed at `3acab485` and `4cf55774`.
- `docs/reference/capture-syntax.md` is over the `bob-docs` budget (6056/6000 words)
  after `a5d1823b`. `just docs-check` fails on it, but CI deliberately does not run
  docs-check (`ci.yml:17`). The in-progress `bob-cli-sz.1` phase owns that doc.
