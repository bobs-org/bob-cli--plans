---
tier: tale
size: medium
title:
  Finish landing Gap Notes — register bob gaps everywhere and pay back its docs words
goal:
  "Fix the four test failures and four reference-page word-budget overages that the Gap
  Notes epic (bob-cli-t2) left behind, then close bob-cli-t2. Behavior does not change:
  only command-catalog and completion registration, test expectations, help snapshots,
  and condensed reference prose."
proposed_by: bbugyi200.athena.bob-cli-t2.land
proposed_with: claude/opus
bead: bob-cli-t2
status: done
---

- **PARENT:**
  [202612/gap_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)
- **BEAD:**
  [bob-cli-t2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t2/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-t2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md)
- **COMMITS:**
  - [d962ee6](https://github.com/bobs-org/bob-cli/commit/d962ee6a3ba5a3c04141e2f75a0cca6e3296221d)
    — feat(gaps): land Gap Notes registration and condense reference prose

# Finish landing Gap Notes (bob-cli-t2)

## Why

The Gap Notes epic (`plan:202612/gap_notes.md`, bead `bob-cli-t2`) has all 13 phases
closed, and its feature works across bob-cli, bob-plugins, and Bob Mac Capture. The land
agent verified the code and found two kinds of leftovers that **this epic caused**, so
they are still epic work:

1. **Four failing tests.** The `bob gaps` group (`list`, `note`, `offer`) and
   `bob capture -g/--gap-note` were never registered with the cross-cutting CLI
   inventories. `cargo test --workspace --no-fail-fast` at bob-cli master `eb75da6f`
   fails:
   - `native::catalog::tests::public_leaves_are_entries_or_excluded`: "public leaf
     ["gaps", "list"] is neither an entry nor excluded". `gaps note` and `gaps offer`
     will fail next.
   - `native::completion::kinds::tests::every_value_arg_has_a_decision`:
     `["capture:gap-note", "gaps note:at", "gaps offer:line"]`.
   - `runner::tests::every_native_command_is_on_exactly_one_canonical_path`: left 109,
     right 106. The three `Gaps*` native commands are missing from the test's `expected`
     list.
   - `help::root_help_matches_sectioned_short_and_long_snapshots` (in `tests/cli`):
     `tests/fixtures/help/root-short.txt` and `root-long.txt` lack the `gaps` row under
     Daily workflow.
2. **Four reference pages over the 6,000-word cap.** These make `just docs-check` fail
   in all three repos. Word counts come from `bob_docs.markdown.count_words`, before the
   epic → now:

   | Page                                                                                        | Before → now | Epic commits                                     |
   | ------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------ |
   | bob-cli `docs/reference/configuration.md`                                                   | 5996 → 6044  | 159f5c36 (the `### gaps` config section)         |
   | bob-cli `docs/reference/vault-format.md`                                                    | 6000 → 6091  | 159f5c36 (the `### Gaps section`)                |
   | bob-cli `docs/reference/json-outputs.md`                                                    | 5998 → 6117  | da91b356, 01294411, 73623166, 555956f5, e0544cdb |
   | bob-plugins `docs/bob-ledger-tools.md` (mounted as `reference/plugins/bob-ledger-tools.md`) | 5999 → 6340  | 872f2fdd, 861186f7, cfffc8b2, da3fc66b           |
   | bob-plugins `docs/develop/plugin-apis.md` (develop cap 8000, warning only)                  | 7909 → 8116  | 872f2fdd, 861186f7                               |

   The `json-outputs.md` overage is the one that the open task `bob-cli-s2` tracks, and
   all of it now comes from this epic.

**Not in scope.** Other agents own these, so leave them alone even though they keep
gates red:

- The clippy-gate errors at `capture_drawers.rs:491/:648`,
  `relation_labels/scan.rs:224/:490`, and `capture_complete/cli.rs:584`, plus four lib
  tests (`pomodoro_themes` TTL sweep, prose `extract_then_inline`, prose
  `relocation_round_trip`, `relation_labels` `catalog_scan_prunes`). All belong to
  active epic `bob-cli-t1`, note #1.
- The clippy errors at `clip_placement.rs:489` and `pomodoro_close.rs:368/:385` (task
  `bob-cli-tf`).
- Nine `tests/cli/areas.rs` failures (active epic `bob-cli-t6.8.1`).
- `bob-navigation-hotkeys.md` at 6077 words (task `bob-cli-rs`, epic `bob-cli-t6`).
- The warning-level `docs/develop/plugins/validation.md` overage.

Governing decisions: `decisions:gap-notes-are-pin-keyed-annotations` (the condensed
reference prose must keep stating the contract faithfully, deferring detail to the
contract page `docs/gap-notes.md`), `decisions:mac-capture-is-a-thin-client`
(`bob gaps offer` is a client protocol endpoint, not a Command Mode action), and
`decisions:bob-cli-releases-ride-a-daily-train` (every change here is additive: no `!`,
no `Cargo.toml` or `CHANGELOG.md` edits).

Read `sase/memory/cli_rules.md` and `sase/memory/docs.md` (through `sase memory read`)
before editing.

## Steps

### 1. Command catalog: register the `gaps` leaves (`src/native/catalog/table.rs`)

Follow the `snooze-*` rows and the `EXCLUDED` table:

- `gaps list` becomes a `reads(...)` entry. Use id `gaps-list`, path
  `&["gaps", "list"]`, a short title such as "List today's gaps and notes", keywords
  such as `gaps`, `gap`, `time`, `notes`, `untracked`, presentation `Report`, and the
  same timeout as `snooze-list`. Keep the rows ordered the way the table already orders
  them.
- `gaps note` goes in `EXCLUDED`, because it takes free text the way `capture` does.
  Reason: "Free-text note; write it from the Gap Note card or a terminal".
- `gaps offer` goes in `EXCLUDED`. Reason: "Client protocol for editor clients that edit
  the ledger themselves; returns one line's offer as JSON".

If Command Mode's catalog surfaces need it, also add an alias or keyword. Add a
catalog-membership assertion for `gaps-list` next to the existing snooze one in
`tests/cli/snooze.rs:596`, or in a gap test file. Re-run the catalog unit tests.

### 2. Completion kinds (`src/native/completion/kinds.rs`)

Add `Entry` decisions:

- `capture` / `gap-note` → `Kind::GapPhrase`. This matches `gaps note -- TEXT`, which
  already uses `GapPhrase`, so `bob capture -g l<TAB>` completes Gap Note phrases. If
  the engine cannot serve that provider for an option value, use `Kind::FreeText` and
  record why in the commit body.
- `gaps note` / `at` → `Kind::FreeText` (an `HHMM` pin).
- `gaps offer` / `line` → `Kind::FreeText` (a ledger line number, like `prose extract`
  `line`).

Run `cargo test --lib completion::` and the Gap Notes completion test.

### 3. Runner canonical-path test (`src/runner.rs`, near line 3026)

Add `NativeCommand::GapsList`, `NativeCommand::GapsNote`, and `NativeCommand::GapsOffer`
to the test's `expected` list in its existing alphabetical position, so that 109 = 109.

### 4. Root help snapshots

Build `bob` and regenerate `tests/fixtures/help/root-short.txt` (`NO_COLOR=1 bob -h`)
and `root-long.txt` (`NO_COLOR=1 bob --help`) from the current binary. Diff them: the
only change should be the `gaps` row, and its long-help counterpart, under Daily
workflow. If anything else differs, stop and investigate before accepting it. Then run
`just docs-gen`, which may regenerate `docs/reference/cli/*`, and keep its output.

### 5. bob-cli reference pages back under the cap

Condense only Gap Notes prose, deferring detail to the budget-exempt contract page
`docs/gap-notes.md`. Do not cut unrelated content to make room.

- `docs/reference/configuration.md` (6044 → at most 6000, target at most 5996). Reduce
  `### gaps` to one or two sentences: the key, its range and default, `off`, and a link
  to [Gap Notes](../gap-notes.md). Move any detail that is missing there into the config
  section of `docs/gap-notes.md`.
- `docs/reference/vault-format.md` (6091 → at most 6000). Reduce `### Gaps section` to
  the row grammar (`- **HHMM** TEXT`), "sparse, last, created with the first note, never
  stores ranges or durations", and the contract link. `docs/gap-notes.md` already owns
  the rest.
- `docs/reference/json-outputs.md` (6117 → at most 6000). Tighten the Gap Notes table
  cells, which grew by about 120 words. For example, collapse the three `bob gaps *`
  rows' Contents cells to brief summaries that link `../gap-notes.md#cli` and
  `#offer-rule`, and shorten the "additive Gap Notes" qualifiers on the
  capture/capture-pomodoros/stats rows.

Recount with:

```bash
uv run --project tools/docs python -c "import pathlib,sys; from bob_docs.markdown import count_words; [print(p, count_words(pathlib.Path(p).read_text())) for p in sys.argv[1:]]" docs/reference/configuration.md docs/reference/vault-format.md docs/reference/json-outputs.md
```

### 6. bob-plugins pages back under the cap

Open bob-plugins with `/sase_repo` and read its `AGENTS.md`.

- `docs/bob-ledger-tools.md` (6340 → at most 6000). The four Gap Notes commits added the
  gap note card, the post-gesture prompts, the rings, tooltips, and Stats Dash notes,
  and the painted `## Gaps` section. Condense that prose into one compact Gap Notes
  subsection, or a short table of surfaces and keys. Link the bob-cli contract
  (`https://bobs-org.github.io/gap-notes/`, or whatever cross-repo link form the page
  already uses for bob-cli contracts) for the rules. Keep every keybinding and user
  gesture (Alt+Click, `n`, Esc/Ctrl+[, `q`, the fill chip, ghost rows) and every heading
  anchor that other pages link to. Grep both repos' docs for `bob-ledger-tools.md#` and
  `bob-ledger-tools/#` anchors before renaming any heading.
- `docs/develop/plugin-apis.md` (8116 → at most 8000; this cap is warning-level).
  Tighten the `api.gapNotes` v1/v2 section that 872f2fdd and 861186f7 added, keeping the
  method signatures and the v2 version guard.

Run `npm run docs:gen` if the page inventory changes, then `npm run docs:check` in
bob-plugins. The page is docs-only and is not deployed to the vault, so you do not need
`bob plugins sync` unless plugin code changed.

### 7. Verify

- `cargo fmt --all -- --check`.
- `cargo test --lib catalog:: completion:: runner::`, plus
  `cargo test --test cli help:: gap_notes` and `cargo test --test cli snooze::`. All
  must pass.
- `cargo test --workspace --no-fail-fast`. The only failures left must be the
  out-of-scope ones named above, which are not caused by this epic: the four lib tests
  and the nine `areas::` CLI tests. Note any of them that have since been fixed
  upstream.
- `just docs-check` in bob-cli. No budget error may remain for `configuration.md`,
  `vault-format.md`, `json-outputs.md`, or `plugins/bob-ledger-tools.md`. Only the
  out-of-scope `bob-navigation-hotkeys.md` error and warning-level develop pages may
  remain. `npm run docs:check` in bob-plugins should show the same result.
- Close task `bob-cli-s2` with a note giving `json-outputs.md`'s new word count and
  saying that the Gap Notes landing resolved its overage:
  `sase bead close bob-cli-s2 --note "<count and commit>"`.

### 8. Close out epic bob-cli-t2 (final step)

1. Run `sase bead epic-symbols bob-cli-t2`. The land agent found no `--epic-symbol`
   entries. If any now appear, resolve each one: wire it up, privatize it, add a
   non-test pragma, or delete it, following the Symvision epic-whitelist policy. Re-key
   one to another bead only when a still-open later bead needs that exemption.
2. Close the epic. Never use `--force` merely to make the close succeed. The note should
   cover the land agent's verification plus your own: all 13 phases verified against
   source and commits in bob-cli, bob-plugins, and bob-mac-capture; Mac CI green at
   019c84f4; plugins synced; follow-up triage recorded in the epic's LANDING TRIAGE
   note; the four registration test failures fixed; the four pages back under budget;
   `bob-cli-s2` closed.

   ```bash
   sase bead close bob-cli-t2 --note "<verification summary>"
   ```

3. Run `just symvision` if the recipe exists. bob-cli's justfile currently has none, so
   skip it and say so in the final response.
4. In the epic's plan file (the PLAN path `sase bead read bob-cli-t2` shows:
   `plan:202612/gap_notes.md` in the plans repo), change the frontmatter `status: wip`
   to `status: done`.
5. `bob-cli-t2` has no `parent_bead`, so no ancestor needs closing.

Commit the bob-cli and bob-plugins changes through the normal SASE finalization. Keep
commit subjects non-breaking: no `!`.
