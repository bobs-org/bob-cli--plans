---
tier: tale
title: Rename ARCH to CLEAN with configured one-letter type accelerators
goal:
  CLEAN replaces ARCH everywhere bob types rename reaches, and a new
  capture.type_accelerators config lets `#c` keep expanding CHORE while `#l` expands
  CLEAN.
size: medium
decisions:
  mac_underline:
    ask:
      Should Bob Mac Capture underline a configured accelerator inside the type name
      (the L in CLEAN)?
    choices:
      underline: Small CaptureCore Swift change plus a macOS CI run; menus show CL̲EAN
      skip:
        bob-cli and config only; the CLEAN row shows no underline until a later Mac
        change
    default: underline
    why:
      Without it the new `l` key is invisible in the menu Bob's contract says underlines
      it
    answer: underline
  clean_trial:
    ask:
      Should CLEAN inherit ARCH's dated trial (review about 2027-01-08, fold into BUILD
      if unused)?
    choices:
      inherit:
        Config comment and the vault trial review task are rewritten to name CLEAN
      permanent:
        Trial sentence and ARCH kill lines are dropped; TEST's trial review stays
    default: inherit
    why: A rename changes the name, not the trial Bryan already scheduled
    answer: inherit
  memory_type_accelerators:
    ask:
      Should the plan add the type-accelerator decision record and mark the
      prefix-expansion record partly superseded?
    memory:
      - decisions:capture-expands-unique-type-prefixes
      - decisions:type-accelerators-claim-one-letter
    default: true
    corrects:
      Per-row `accelerator` values identify the shortest prefix that passes the same
      gates.
    answer: true
proposed_by: bbugyi200.athena.1lv
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-10 07:38:28
status: wip
---

# Rename `#ARCH` to `#CLEAN`, with configured one-letter type accelerators

## Goal

Finish the `^rename-arch` task in `~/bob/bob.md`:

> Rename `#ARCH` to `#CLEAN`!
>
> - Add support for configuring alternate type lead character (use `c` to expand
>   `#CHORE` and `l` to expand `#CLEAN`)

End state, with both types configured:

```text
#c  →  #chore Buy ▌     (CHORE's existing lead)
#l  →  #clean ▌         stored as [type:: CLEAN], orange
=c  →  =CHORE           =l  →  =CLEAN          (and x=c / x=l)
#ch →  CHORE            #cl →  CLEAN           (ordinary unique prefixes still work)
```

Why the subtask is needed: today `#c` expands to CHORE because CHORE is the only
configured type starting with C. Adding CLEAN makes `#c` ambiguous, so CHORE would need
`#ch` and CLEAN `#cl`. The TEST/ARCH research (vault ref
`ref/chat/test_and_arch_task_types.md`, finding 4) found exactly this. Bryan's task
answers it: let config give a type an explicit one-letter key.

"Type lead" already means the title word in `capture.type_leads` (`CHORE: Buy`). To keep
the two apart, the new key is called a **type accelerator**. That matches the
`accelerator` field completion rows already carry and the menu letter the Mac
underlines.

## Governing decisions

- `decisions:capture-expands-unique-type-prefixes`: the unique-prefix `auto_apply`
  contract this plan extends. Its prefix-only clause becomes partly superseded (see the
  memory decisions).
- `decisions:capture-type-expansion-types-the-lead`: an accelerator expansion of a
  lead-bearing row types the lead exactly like a prefix expansion. No change.
- `decisions:mac-capture-is-a-thin-client`: Bob decides the target. The Mac only applies
  `auto_apply` and renders `accelerator`. bob-cli lands first.
- `decisions:capture-keystrokes-have-latency-budgets`: the `#`/`=` menu lane stays ≤ 50
  ms p95. State the lane cost with an A/B bench.
- `decisions:pomodoro-names-are-configured-types` and
  `decisions:pomodoro-theme-is-one-component`: CLEAN must be under `types:` before
  `bob types rename` targets it.
- `decisions:theme-hide-is-recent-only`: a hidden type still blocks prefixes and is
  never an expansion target. That includes the target of an accelerator.
- `decisions:bob-cli-releases-ride-a-daily-train`: don't touch `Cargo.toml` versions or
  `CHANGELOG.md`. Every change here is additive, so no `!`.

## Part A — bob-cli: `capture.type_accelerators`

### A1. Config loader (`src/native/config/capture.rs`)

Add `load_type_accelerators_config(path)`. Model it on `load_type_leads_config` and
`parse_type_leads_config`: tolerant and independent of every other key, with bounded
warnings (the same limits as type leads). A missing key or `null` means no accelerators.
Shape:

```yaml
capture:
  type_accelerators:
    CHORE: c
    CLEAN: l
```

Per-entry rules. A bad entry is skipped with a warning naming
`capture.type_accelerators.<NAME>`:

- The key must be a string type name that normalizes to a non-empty key. It must not be
  reserved for clock tags (`clock_tags::is_reserved_type_name`). If several spellings
  normalize to one key, skip all of them, like type leads.
- The value must be `null` (no accelerator) or a string of exactly one ASCII letter.
  Store it lowercased.
- The letter must occur in the type name's `selector_slug`, case-insensitively. This
  keeps the target row reachable through the menus' ordinary substring match and gives
  the Mac a letter to underline. So `CLEAN: l` passes and `CHORE: x` is refused.
- The letter must not be able to start a reserved clock tag. Reuse the clock-tag prefix
  test that `auto_apply::reserved_clock_prefix` applies (move it somewhere shared, don't
  copy it). Today this refuses `o` and `u`.
- If two types claim the same letter, skip both.

Export it from `src/native/config/mod.rs` beside `load_type_leads_config`.

### A2. Completion semantics (`src/native/capture_complete/auto_apply.rs` and callers)

An accelerator is **active** when its type is under `types:` and is not hidden. An
inactive entry behaves as if it were absent.

1. **Claim beats prefix.** In `task_type`, `pomodoro_start_name`, and
   `pomodoro_past_name`, a one-letter query that equals an active accelerator
   (case-insensitive) makes that type the `auto_apply` target. It wins against:
   - other configured types sharing the prefix (CLEAN vs CHORE on `c`);
   - Today-name prefix blockers. Otherwise a same-day open CLEAN session would block
     `=c` → CHORE.

   Every other existing gate still applies unchanged:
   - eligible context;
   - unquoted and unescaped;
   - the target row is present in the response, not hidden, and not refused;
   - the replacement changes the draft;
   - `replacement_is_safe` / `reparse_matches`.

2. **Claimed letters are not prefixes.** A one-letter query equal to an active
   accelerator never selects any other type. `shortest_prefix` skips any candidate
   prefix that equals another type's active accelerator. Multi-letter prefixes are
   unaffected: `ch` → CHORE and `cl` → CLEAN still expand.
3. **Row `accelerator`.** The row's `accelerator` is its active configured letter when
   `accelerator_is_safe` accepts that letter. Otherwise it is the shortest safe prefix,
   as today. A type whose shortest prefix is a claimed letter falls through to its next
   safe prefix.
4. **`overtype`** (Pomodoro contexts only) is unchanged. It is the remaining slug when
   the letter is the slug's first letter (`=c` → CHORE gives `"hore"`) and `null`
   otherwise (`=l` → CLEAN). `task_type` keeps `null`.
5. **Visibility.** When the query equals an active accelerator, the target row must
   appear in the response and never be truncated. Rank it with the prefix matches, ahead
   of substring rows:
   - the `#` menu: `task_types.rs` `match_rank` / ordering;
   - the `=`/`x=` menus: `theme_menu.rs` `compose`, including the `take(12)` on catalog
     rows, plus the task-aware variant.
6. **No grammar change.** Capture parsing, `resolve_accepted_type_name`, shell
   completion (`build_for_shell`), and every write path stay exact-name. A literal `#l`
   submitted from the CLI is still the unconfigured type `L`. `schema_version` does not
   change.

**Plumbing.** Read the accelerators at most once per `capture-complete` request, and
only in the three eligible contexts. `task_types::build` already reads the config file
for type leads, so share that one read and parse where practical (or the request's
`RequestScope`). Never read per row. Carry the active letter on `ConfiguredType`, or an
equivalent map passed into `decorate`, and into the menu ranking.

### A3. `bob types` parity (`src/native/pomodoro_themes/cli.rs`, `rename.rs`)

Mirror how type leads are handled:

- `bob types list`:
  - add an optional `themes[].accelerator` (JSON, additive), shown only for an active
    entry;
  - show it in human output next to the lead;
  - surface loader warnings;
  - warn "capture.type_accelerators.NAME is not in the configured types vocabulary; it
    will not apply" for inactive-by-vocabulary entries (compare `cli.rs` ~301–316).
- `bob types rename`: like the lead guard at `rename.rs` ~1144, an OLD with an
  accelerator requires NEW to have one first. The refusal is `config_reference`, reading
  "OLD has a type accelerator; add capture.type_accelerators.NEW first". ARCH has none,
  so this does not affect Part C.

### A4. Tests

- **Loader unit tests:**
  - valid map;
  - `null`;
  - non-string value;
  - two letters;
  - a non-letter or digit;
  - a letter not in the name;
  - reserved `o`;
  - duplicate letter;
  - duplicate normalized key;
  - a reserved type name;
  - warning bounds.
- **Completion tests.** Extend `tests/cli/capture/complete_task_types.rs` and the
  Pomodoro-name completion tests. Use a temp config with `types:` CHORE, CLEAN, BUILD,
  FIX, `type_leads: {CHORE: Buy}`, and `type_accelerators: {CHORE: c, CLEAN: l}`:
  - `#c` → `auto_apply` on CHORE, carrying the `Buy` lead;
  - `#l` → CLEAN;
  - `#ch` / `#cl` still expand;
  - row accelerators are CHORE `c`, CLEAN `l`, BUILD `b`;
  - without `type_accelerators`, `#c` has no `auto_apply` and CHORE's accelerator is
    `ch`;
  - `=c` with an open (not running) CLEAN session today → CHORE with overtype `"hore"`;
  - `=l` → CLEAN with overtype `null`;
  - `x=l` → CLEAN;
  - hidden CLEAN → `#l` has no `auto_apply` and CLEAN has no accelerator;
  - an accelerator for an unconfigured type is inert;
  - a quoted or escaped query is never expanded.
- **`bob types list` JSON** includes `accelerator`, and the rename guard refuses as
  specified.

### A5. Docs (read the `docs.md` reference memory first; run `just docs-check`)

- `docs/reference/configuration.md`: add a `capture.type_accelerators` row after
  `capture.type_leads`.
- `docs/capture.md`:
  - next to the "Type leads" paragraph (~line 856), add a short "Type accelerators"
    paragraph with the CHORE/CLEAN example;
  - in the `auto_apply` contract (~line 11630), state the claim rule, the Today-blocker
    override, claimed letters, and that `accelerator` may now be a configured letter
    that is not a leading prefix.
- `docs/task-types.md`: document `themes[].accelerator` beside `themes[].lead`
  (~line 1122) and the rename guard beside the lead guard (~line 789).

### A6. Gates

- `just check`, or at least `just fmt lint test` for the touched crates.
- `just docs-check`.
- Latency A/B: run
  `BOB_DIR=~/bob scripts/dev/bench_capture -b <pre-change bob> -b <built bob> -o complete-hash,complete-eq -r 10`.
  Record the before/after numbers in the commit body. A regression beyond noise on
  either lane must be fixed, not reported.

## Part B — Bob Mac Capture underline (only if `mac_underline = underline`)

> [!decision] mac_underline = skip Skip Part B. In the final report, say the CLEAN row
> shows no underline in the Mac menus.

Open `bob-mac-capture` with `/sase_repo` and read its `AGENTS.md`. In
`Sources/CaptureCore/CompletionRowContent.swift`, change
`completionAcceleratorRange(in:accelerator:)` to:

1. keep today's leading case-insensitive prefix match;
2. else, when the accelerator is exactly one character, return the range of that
   character's first case-insensitive occurrence in the text;
3. else return `nil`.

This feeds both the `#` menu (`CaptureTaskTypeMenuPresentation`) and the Pomodoro rows
(`CompletionRowContent`), so no view code changes.

- Update the doc comments that say "leading" / "not a prefix".
- Extend `Tests/CaptureCoreTests/CaptureTypeExpansionTests.swift`:
  - `("CLEAN", "l") → 1..<2`;
  - `("CHORE", "c") → 0..<1`;
  - `("BUILD", "x") → nil` still holds;
  - a multi-letter non-prefix stays `nil`.
- Fix any `docs/` page that describes the underline as prefix-only (`just docs-check`).
- Only CaptureCore changes, so `just portable-check` on athena compiles it.
- Then follow the repo rules: run `Scripts/macos-ci-check` before landing, and watch the
  exact-SHA macOS run to green with `/sase_monitor` after the push.

No bob-cli change depends on Part B. Older Mac builds simply skip the underline for a
non-prefix accelerator.

## Part C — Config and vault rename

### C1. chezmoi config

Open `chezmoi` with `/sase_repo` and read its `AGENTS.md`. Edit
`home/dot_config/bob/config.yml`. Never edit `~/.config/bob/config.yml` directly. In one
edit:

- **`types:` block:**
  - replace `ARCH: orange # reshape how it works…` with
    `CLEAN: orange # reshape how it works, not what it does: unify, consolidate, migrate, split`;
  - keep alphabetical order: BUILD, CHORE, CLEAN, FIX, …;
  - strict validation drops the whole `types:` block on any error, so keep the syntax
    exact.
- **Comment above `types:`:**
  - `clean_trial = inherit`: rewrite the ARCH trial sentence to "CLEAN (renamed from
    ARCH on 2026-12-10) is a trial until about 2027-01-08; if unused,
    `bob types rename CLEAN BUILD` folds it back in one commit."
  - `clean_trial = permanent`: delete that trial sentence.
- **`capture:` block:** right after `type_leads`, add:

  ```yaml
  # Type accelerators: one letter of the type's name that expands it in the
  # `#`, `=`, and `x=` menus, beating ordinary prefixes (`#c` → CHORE even with
  # CLEAN configured; `#l` → CLEAN). Older bob builds ignore this key
  # (bob-cli docs/capture.md).
  type_accelerators:
    CHORE: c
    CLEAN: l
  ```

  The `capture` mapping is read as an untyped YAML value, so released builds ignore the
  new key.

### C2. Vault rename (shared vault; uses the installed `bob`)

Run the rename against the edited checkout config, because `~/.config/bob/config.yml`
only picks the edit up after the chezmoi commit is applied:

```bash
BOB_CONFIG_FILE=<chezmoi checkout>/home/dot_config/bob/config.yml bob types rename ARCH CLEAN --dry-run
BOB_CONFIG_FILE=<chezmoi checkout>/home/dot_config/bob/config.yml bob types rename ARCH CLEAN
```

The planning dry run (with CLEAN added to a temp copy of the config) reported:

- `sase.md` line 703, one task type: ARCH → CLEAN;
- 0 sessions, 0 defaults, 0 off-clock types;
- color follows CLEAN as orange.

Expect the same. The real run takes `bob_sync.lock`, pre-syncs, verifies, and makes one
vault commit `bob types rename: ARCH → CLEAN`, then post-syncs. If it refuses or the
counts differ, stop and report. Don't hand-edit task fields. Undo is `git revert` of
that commit in `~/bob` plus `bob vault-sync`.

### C3. Vault prose (follows `clean_trial`)

> [!decision] clean_trial = inherit CLEAN keeps ARCH's review date and kill criteria
> under its new name.

> [!decision] clean_trial = permanent CLEAN is permanent; only TEST stays on trial.

`bob types rename` never touches prose. In `~/bob/bob.md`, the
`#task Review TEST/ARCH trial` block:

- **`clean_trial = inherit`:**
  - retitle it to `Review TEST/CLEAN trial`;
  - in its children, change `ARCH` to `CLEAN`, including `bob types rename CLEAN BUILD`.
- **`clean_trial = permanent`:**
  - retitle it to `Review TEST trial`;
  - delete the two `Kill: ARCH …` children;
  - change "both survive" to "TEST survives".

Leave every other byte, field, and status alone. Then run `bob vault-sync`. Leave the
`^rename-arch` task and `#task Add new #CLEAN task type!` for Bryan to close. The final
report should say this rename also delivers the second one.

### C4. Rollout notes for the final report

- The chezmoi commit lands through the SASE finalizer. Afterwards,
  `chezmoi update -a --force` must run on athena, apollo, and the Mac (chezmoi
  `AGENTS.md`). Say this is pending if the turn ends before it can run.
- Until the bob-cli change rides the release train, released `bob` builds treat `#c` as
  ambiguous: use `#ch` / `#cl`. This lasts at most a day.

## Part D — Memory (`memory_type_accelerators`)

> [!decision] memory_type_accelerators Both edits below are one supersession: the new
> record replaces the claims that Part A makes false in
> `decisions:capture-expands-unique-type-prefixes`.

Use `/sase_memory_write`. Then run `sase memory init`.

- **New record.** Create `sase/memory/decisions/type-accelerators-claim-one-letter.md`.
  Model its frontmatter on the sibling `capture-*` records (`summary`,
  `metadata.requested`, aliases such as "type accelerator", "configured type key").
  - **Title:** "A Configured Type Accelerator Claims One Letter".
  - **Body sections:** Applies to / Claim / Why / Cost / Reopens when / Evidence.
  - **Claim:** `capture.type_accelerators` maps a configured type to one letter of its
    name. In the three eligible contexts, that letter expands the type, beating prefix
    competitors and Today-name blockers, under every other existing gate. A claimed
    letter never prefix-expands another type. Rows report the letter as `accelerator`.
    Grammar and write paths stay exact-name. The Mac renders Bob's letter.
  - **Why:**
    - CLEAN alongside CHORE would cost CHORE its one-key `#c`;
    - Bryan asked for `c`→CHORE and `l`→CLEAN;
    - rejected alternatives:
      - keeping ARCH;
      - putting the letter inside `types:` values (strict validation would drop the
        whole vocabulary on older builds);
      - a Mac-side key map (thin client);
      - resolving letters at submit time (grammar change);
      - letters outside the name (unreachable through the menu, nothing to underline).
  - **Cost:**
    - typing a full name whose first letter another type claims (`=clean`) expands the
      claimant; use the accelerator, or ⌘Z to restore the literal;
    - a claimed letter is no longer anyone's prefix.
  - **Evidence:**
    - vault task `^rename-arch` in `~/bob/bob.md`;
    - this plan;
    - the TEST/ARCH research finding 4;
    - the implementing commit.
- **Supersession mark.** In
  `sase/memory/decisions/capture-expands-unique-type-prefixes.md`:
  - turn `metadata.superseded_by` into a list that adds
    `decisions:type-accelerators-claim-one-letter`;
  - append one back-link sentence to its existing "Superseded in part" paragraph: the
    prefix-only target clause and the shortest-prefix `accelerator` clause are retired
    by `[[decisions:type-accelerators-claim-one-letter]]`.

  Change no other byte of the accepted body.

- **If `memory_type_accelerators` is answered `false`:** edit neither note. Follow
  `/sase_memory_write`'s declined-change rule: file one `memory` task bead through
  `/sase_new_task` with both note paths and the proposed change, unless a human reviewer
  turned the decision off.

## Order of work

1. Part A (bob-cli code, tests, docs, bench).
2. Part D (memory) in the same bob-cli change.
3. Part B (Mac), if chosen. It is independent of A at build time.
4. Part C last. C1, then C2, then C3, so the vault rename sees the final config.

## Out of scope

- A `type_leads` entry for CLEAN.
- Accelerators for album/notebook/prose `@1-3` completion
  (`^album-nbook-prose-file-cmpl` is a separate task).
- Middle-character fuzzy expansion.
- Editing ARCH mentions in historical research refs or `done/`.
