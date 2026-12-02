---
tier: tale
size: medium
title:
  Finish landing bob-cli-su — repair name-closure tests and refusal copy, then close the
  epic
goal: "`just check` is green again on bob-cli master. The name-closure refusal echoes
  what the user typed and suggests a spelling that actually mints the suggested type.
  Epic bob-cli-su is closed and its plan file is marked done.

  "
proposed_by: bbugyi200.athena.bob-cli-su.land
proposed_with: claude/opus
bead: bob-cli-su
status: done
---

- **PARENT:**
  [202612/capture_type_unique_prefix_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)
- **BEAD:**
  [bob-cli-su](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-su/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-su.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.land.md)
- **COMMITS:**
  - [fa1e38e](https://github.com/bobs-org/bob-cli--plans/commit/fa1e38eadbd8159fc432f1bf86f51e8e4600255d)
    — chore(plans): mark capture_type_unique_prefix_expansion done

# Plan: Finish landing bob-cli-su

## Context

Epic `bob-cli-su` ("Unique-prefix task-type expansion in the capture panel",
`plan:202612/capture_type_unique_prefix_expansion.md`) has all five phases closed. The
land agent checked each phase against the source and the cross-repo commits:

- bob-cli `e812f1b1` (name-closure), `e440758a` (wire-auto-apply), and `d6411865`
  (decision record).
- bob-plugins `52934af1`.
- bob-mac-capture `e745a3e9`, `167675c7`, `79ab6a15`, and `d851150b`. Exact-SHA macOS CI
  is green on `d851150b`.

The shared name-closure vectors are byte-identical in bob-cli and both bob-plugins
copies. Probing `bob capture-complete` reproduces every row of the plan's worked-example
table. The land agent also reviewed the integration: none of the seven commits that
landed on master during the epic adds a Pomodoro-name mint path. The mint-gate call
sites match `e812f1b1`. `sase bead epic-symbols bob-cli-su` lists nothing.

Two kinds of epic-caused defects remain. Both come from `bob-cli-su.1` (name-closure),
and this tale fixes them.

**A. `just check` fails 12 tests** (recorded in epic notes #1 and #2, and still failing
on master `e8349148`). Every failure refuses with `pomodoro_name_not_configured`:

- Lib, `src/native/capture/tests/assembly.rs`:
  - `completed_multiword_reuse_keeps_spelling`
  - `exact_name_literal_creates_exact_spelling`
  - `named_pomodoro_link_creates_in_empty_and_crlf_sections`
  - `named_pomodoro_creation_ignores_cancelled_nested_and_fenced_entries`
  - `named_pomodoro_link_creates_placeholder_on_no_open_match`
- Lib, the `tests` module of `src/native/capture_pomodoro_name.rs`:
  - `dry_run_returns_the_plan_without_writing`
  - `names_a_placeholder_with_a_plus_and_returns_a_selectable_slug`
  - `names_a_placeholder_on_an_lf_note_and_returns_the_updated_ref`
  - `names_a_crlf_note_without_touching_other_bytes`
  - `recovers_a_shifted_line_and_repairs_an_untypeable_name`
- CLI:
  `tests/cli/capture/plan_budget.rs::capture_stale_strict_key_allows_session_starts` and
  `tests/cli/capture/task_toggle.rs::capture_task_toggle_batch_uses_staged_snapshots_and_rolls_back`.

Root causes:

- The 10 lib tests set no `BOB_CONFIG_FILE`. The new gate
  (`require_mintable_name(None, …)` → `config::load_theme_sources()`) therefore reads
  the developer's real `~/.config/bob/config.yml`, and its `types:` block (BUILD, CHORE,
  FIX, MEET, PLAN, READ, WRITE) refuses the names these tests mint: DEEP WORK, BUGS,
  C++, REAL, and others. The tests become non-hermetic and red on any machine with a
  vocabulary configured.
- The 2 CLI tests mint names that their own temp configs do not configure:
  - `=FRESH` against `types: NEWT`.
  - `@dev:first#deep-work`, which canonicalizes to `DEEP-WORK`, against
    `types: "DEEP WORK"`.

**B. The refusal copy is wrong.** Observed with the debug `bob` and
`types: {"DEEP WORK", FIX}`:

| Draft                      | Today's message (abridged)                                                | Problem                                                          |
| -------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `Work @dev:nid1#"SNACK"`   | `` `##"SNACK"` is not one of your types; … ``                             | Doubled `#`; the user typed `#"SNACK"`                           |
| `Work @dev:nid1#deep-work` | ``…; did you mean `#deep-work`? Add DEEP-WORK …``                         | The suggestion is the refused token itself                       |
| `=#deep-work`              | `` `=DEEP-WORK` is not one of your types; did you mean `=deep-work`? … `` | Echo is uppercase and loses `#`; `=deep-work` is a grammar error |
| `x=#deep-work`             | `` `x=DEEP-WORK` …; did you mean `x=deep-work`? … ``                      | Same as the row above                                            |
| `=deep`                    | `` `=DEEP` is not one of your types; … ``                                 | Echo is not what was typed                                       |

The causes are in `src/native/pomodoro_themes/mod.rs`:

- `authored_pomodoro_token` always writes `{form_prefix}#"…"` for literals, so the `#`
  link form doubles.
- `pomodoro_name_not_configured_message` suggests `{form_prefix}{selector_slug(name)}`.
  That ignores whether the slug canonicalizes back to the type, and whether the `=`/`x=`
  form needs a `#` before the slug.
- The start (`src/native/capture/pomodoro_start.rs`) and past
  (`src/native/capture/pomodoro_past.rs`) gate calls pass an already-canonical,
  uppercased selector as the authored text.

### Governing decisions

- `decisions:pomodoro-names-are-configured-types`: the closure rule stays exactly as is.
  This tale changes only test fixtures and teaching copy, never which names mint. A
  plain `#deep-work` still refuses when only `DEEP WORK` is configured. The quoted
  literal `#"DEEP WORK"` is the way to mint a multi-word type, and completion already
  offers it.
- `decisions:capture-sigils-say-where-what-how`: commit-time spelling stays exact. Do
  not add slug-to-configured-type resolution at mint time.
- `decisions:pomodoro-theme-is-one-component`: name identity is per `+` component, via
  `normalize_component`.
- `decisions:capture-expands-unique-type-prefixes`: unaffected. Do not touch
  `src/native/capture_complete/auto_apply.rs`.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit the `Cargo.toml` version
  or `CHANGELOG.md`. This is a non-breaking `fix(capture): …` commit.

No memory note becomes false through this work, so no memory edits are planned.

## Step 1 — Make the 10 lib tests hermetic

In each listed lib test, hold a `crate::native::env::TestEnvGuard` for the whole test
body that sets `BOB_CONFIG_FILE` to a config file inside the test's own temp dir.
`src/native/capture_complete/tests/directives.rs` shows the pattern:
`TestEnvGuard::set(&[("BOB_CONFIG_FILE", Some(config.as_os_str()))])`. Never call
`std::env::set_var`.

- Give that config **no `types:` block**, either an empty file or a nonexistent path
  inside the temp dir. These tests then exercise the open, ungated mint they were
  written for: spelling reuse, literal spelling, CRLF and empty sections, fenced
  lookalikes, and placeholder naming.
- Name-closure refusal coverage already lives in `src/native/pomodoro_themes/tests.rs`
  and `tests/cli/capture/name_closure.rs`.
- The `assembly.rs` tests call `insert_pomodoro_child_block` directly, with no temp dir.
  Add a small shared helper in that test module that creates a temp dir (follow an
  existing `TempDir` helper in the crate's tests) and returns the guard together with
  the dir. Do not copy the setup into each test.
- In `capture_pomodoro_name.rs`, reuse the module's existing `TempDir`.
- Add one lib test in `capture_pomodoro_name.rs`. It configures `types:` with `FIX`,
  names a placeholder `SNACK`, and asserts the `pomodoro_name_not_configured` code and
  an unchanged note. That proves the hermetic config is really the one read.

## Step 2 — Fix the 2 CLI tests

- `capture_stale_strict_key_allows_session_starts`: add `FRESH` to the test's `types:`
  block (`types:\n  NEWT: magenta\n  FRESH: green\n`). Confirm that `three_theme_day()`
  still makes FRESH a fourth theme past the strict cap. Keep both assertions:
  `creates_pomodoro == true` and `plan_budget` present.
- `capture_task_toggle_batch_uses_staged_snapshots_and_rolls_back`: change the first
  draft item to the configured literal, `New work @dev:first#"DEEP WORK"`.
  - Items 2 and 3 (`@cash+alpha #deep-work`, `@cash+beta #deep-work`) should then
    relocate into the **staged** DEEP WORK entry that item 1 created. That strengthens
    the test's purpose: later items see earlier staged writes.
  - Run the test. Replace the expected day file with the real output, and assert that
    the three links (`[[dev#^first]]`, `[[cash#^alpha]]`, `[[cash#^beta]]`) sit under
    one `- [ ] () — DEEP WORK` entry, with no `DEEP-WORK` entry.
  - If the output instead shows two DEEP WORK entries, stop and investigate. That would
    be a staged-snapshot bug, not a fixture issue.
  - Keep the cash-file and rollback halves unchanged.

## Step 3 — Correct the refusal copy

All changes stay inside the existing helpers in `src/native/pomodoro_themes/mod.rs` and
their callers. The form prefixes in use are `"="`, `"x="`, `"#"` (link suffix, toggle
ledger, `insert_named_pomodoro_child_block`), and `""` (`capture-pomodoro-name`,
`types rename`/`split`).

1. **Literal echo.** In `authored_pomodoro_token`, a literal in the `#` form renders
   `#"NAME"`, not `##"NAME"`. Factor one private `literal_token(form_prefix, name)`
   helper: `#"…"` when `form_prefix == "#"`, `{form_prefix}#"…"` otherwise, and the bare
   name for `""`. Escape `\` and `"` the way `theme_menu::lossless_replacement` does.
   Use the same helper for literal suggestions.
2. **Plain echo for `=`/`x=`.** The echo must be a token the user could have typed in
   that form. Prefer the user's own selector spelling where the call site has it.
   Otherwise build it as
   `{form_prefix}{capture_language::start_name_spelling(&selector_slug(selector))}`.
   With that rule, `=#deep-work` echoes `=#deep-work` and `=deep` echoes `=deep`. The
   `#` link form keeps echoing its raw selector (`#snack`), which is already correct.
3. **Suggestions that mint.** In `pomodoro_name_not_configured_message`, spell each
   suggested configured type `name` as follows:
   - Use the plain slug only when
     `capture_pomodoros::canonicalize_pomodoro_name(&slug).as_deref() == Some(name)`. In
     the `=`/`x=` forms, spell it through `start_name_spelling`, giving `=fix`, or
     `=#fix3` for a name that needs the hash.
   - Otherwise use `literal_token(form_prefix, name)`: `#"DEEP WORK"`, `=#"DEEP WORK"`,
     `x=#"DEEP WORK"`.
   - The `""` form keeps the bare configured name.
   - Literal-form refusals keep suggesting literals.
4. **Nit.** The doc comment at the top of `src/native/capture/pomodoro_start.rs`
   ("Composed start token for a suggested existing Pomodoro…") belongs to
   `named_start_suggestion`. Move it there, and give `refuse_unmintable_pomodoro_name`
   an accurate one-line doc.

Expected messages after the fix, with `types: {"DEEP WORK", FIX}` (the path portion is
elided):

- `Work @dev:nid1#"SNACK"` →
  `` `#"SNACK"` is not one of your types; add SNACK under `types:` in … to use it ``
- `Work @dev:nid1#deep-work` →
  `` `#deep-work` is not one of your types; did you mean `#"DEEP WORK"`? Add DEEP-WORK under `types:` in … to use it ``
- `=#deep-work` →
  `` `=#deep-work` is not one of your types; did you mean `=#"DEEP WORK"`? Add DEEP-WORK … ``
- `x=#deep-work` → the same shape with `x=` (put the fixture's FIX session in a closed
  state so the past record does not trip the overlap check first)

**Tests.**

- Add unit tests in `src/native/pomodoro_themes/tests.rs` for `authored_pomodoro_token`
  and `pomodoro_name_not_configured_message`. Cover each form (`=`, `x=`, `#`, `""`),
  literal and plain, plus a round-tripping single-word type (`FIX` → `=fix`) and a
  multi-word type (`DEEP WORK` → quoted).
- Extend `tests/cli/capture/name_closure.rs` with the `#deep-work`/`DEEP WORK`
  suggestion case and the `#"SNACK"` link-literal echo. Assert the code and the message
  substrings.
- Update any existing assertion on the old copy. Search with
  `rg -n 'is not one of your types' src tests`.

## Step 4 — Verify

- Run `just check`. It must pass fmt, clippy, and every test binary. Do not run
  `just check-full`.
- The docs quote the refusal code, not its copy (`docs/task-types.md`,
  `docs/reference/cli/*`), so no docs regeneration is expected. If you change any clap
  help, first read the `docs.md` reference memory, then run `just docs-gen` and
  `just docs-check`.
- Spot-check the four expected messages above against the rebuilt debug `bob`, using a
  temp vault plus `BOB_CONFIG_FILE`, `BOB_DAY_FILE`, and `BOB_NOW`.

Commit as `fix(capture): repair name-closure test isolation and refusal copy`. Do not
touch `Cargo.toml` versions or `CHANGELOG.md`.

## Step 5 — Close out epic bob-cli-su (final step, same turn)

Do this right after Step 4 passes locally. Do not wait for this commit's push or CI.

1. Run `sase bead epic-symbols bob-cli-su`. At landing time it listed none. If any
   appear, resolve each one by wiring it up, privatizing it, adding a non-test pragma,
   or deleting it, per the Symvision epic-whitelist policy. Re-key a Justfile entry only
   if a still-open later bead needs that exemption.
2. Close the epic. Fill the angle brackets with the real outcomes:

   ```bash
   sase bead close bob-cli-su --note "Landing verified: phases .1-.5 match their notes and source. Cross-repo: bob-cli e812f1b1/e440758a/d6411865, bob-plugins 52934af1, bob-mac-capture e745a3e9..d851150b with exact-SHA macOS CI green on d851150b; name-closure vectors byte-identical in bob-cli and both plugin copies; worked-example auto_apply table reproduced via capture-complete. Integration: the 7 non-epic commits since e812f1b1 (14a3d33c..e8349148) add no Pomodoro-name mint paths; mint-gate call sites unchanged. Landing tale fixed the epic-caused failures from notes #1/#2 (10 lib tests now pin BOB_CONFIG_FILE via TestEnvGuard; plan_budget and task_toggle CLI fixtures configure the names they mint) and the refusal copy (no ##\"…\" literal echo, grammatical =/x= echo, suggestions that mint, e.g. #\"DEEP WORK\"). just check green on <SHA or tree>. Follow-ups: bob-cli-su.1 clippy follow-up declined (already resolved on master); no others proposed."
   ```

   Never pass `--force` merely to make the close succeed. If the close is rejected
   because of leftover `--epic-symbol` entries, clean them up as in item 1 and close
   again.

3. Run `just symvision` if the recipe exists. This repo's `justfile` has no such recipe
   at planning time; if it is still missing, say so in your final response.
4. In the epic's plan file (the PLAN path that `sase bead read bob-cli-su` prints for
   `plan:202612/capture_type_unique_prefix_expansion.md`), change the frontmatter
   `status: wip` to `status: done`.
5. `bob-cli-su` has no `parent_bead`, so nothing further cascades.

## Out of scope

- Resolving a plain slug (`#deep-work`) to a configured multi-word type at mint time.
  That would change commit-time matching, which
  `decisions:capture-sigils-say-where-what-how` keeps exact.
- Making every lib test hermetic against host config. Fix only the 10 tests this epic
  broke.
- Any change to the Mac or plugin repos. Their phases landed and verified clean.
