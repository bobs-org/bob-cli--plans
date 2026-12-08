---
tier: tale
size: small
title: Add TEST and ARCH task types via chezmoi config, with ARCH as a dated trial
goal:
  "`#t` and `#a` one-key into configured TEST and ARCH types on every host, with no bob
  code change, verified before commit, and a dated review that can fold ARCH back."
decisions:
  arch_now:
    ask: Should ARCH ship now, as a dated trial, alongside TEST?
    choices:
      now:
        "Add ARCH (orange, #a) now; review ~2027-01-08 and fold back with one rename if
        unused"
      defer: "Ship TEST only; #a stays free and the orange slot stays in reserve"
    default: now
    why: Bryan asked for it, and `bob types rename ARCH BUILD` makes reversal one commit
    answer: now
  arch_lead:
    ask: "Should a lead word follow the #arch marker when #a expands?"
    choices:
      none: "No lead, like CHORE and MEET; #a gives `#arch ▌`"
      simplify: "Lead Simplify; #a gives `#arch Simplify ▌`"
      improve: "Lead Improve, as originally requested; #a gives `#arch Improve ▌`"
    default: none
    why:
      0 of ~58 structural tasks start with Improve; ~85% of Improve titles are BUILD
      polish
    answer: none
  test_lead:
    ask: "Which lead should #t type after the #test marker?"
    choices:
      e2e_test: E2E test, as requested; 61-66% of past verification titles start with it
      verify: Verify; broader, fits manual checks that are not end to end
      test: Test; shortest and least specific
    default: e2e_test
    why: Best hit rate of any lead in the system, and one Backspace peels it when wrong
    answer: e2e_test
  retype_open_tasks:
    ask: Should the coder retype the open verification and structural tasks itself?
    choices:
      bryan:
        Coder lists re-checked candidates; Bryan retypes each via the Task Card t stage
      coder:
        Coder hand-edits [type::] on unlinked, unscheduled candidates; lists the rest
      none: No retypes; only new tasks use TEST and ARCH
    default: bryan
    why:
      Task Card retypes move live links; raw edits and capture retypes can break the
      ledger
    answer: bryan
  review_reminder:
    ask:
      Capture one PLAN task in bob.md, scheduled for 2027-01-08, that names the trial's
      kill criteria?
    default: true
    why:
      The kill gate is the price of shipping ARCH now; it only fires if something dated
      points at it
    answer: true
proposed_by: bbugyi200.apollo.research.8g.plan
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-08 07:58:44
status: wip
---

# Add TEST and ARCH task types (config-only, ARCH as a dated trial)

## Context

Bryan's vault task `^test-and-arc` in `~/bob/bob.md` asks for two new task types:
`#TEST` (verify a feature or fix) and `#ARC` (improve architecture), with `#t` expanding
to `#TEST E2E test ` and `#a` to `#ARC Improve `.

The research lead's report
(`research:202612/test_and_arch_task_types/test_and_arch_task_types__final.md`)
recommends **building both as a config-only change**. The capture machinery has already
shipped. `types:` is the closed, user-owned vocabulary, and `capture.type_leads` is each
type's title lead (`decisions:pomodoro-names-are-configured-types`). A unique prefix of
one configured type auto-applies after one key
(`decisions:capture-expands-unique-type-prefixes`), and the expansion types the lead
(`decisions:capture-type-expansion-types-the-lead`). Bob Mac Capture only renders what
bob returns (`decisions:mac-capture-is-a-thin-client`). Hues come from config first
(`decisions:theme-hue-is-config-pin-exempt-area-hash`).

This plan does not trigger `decisions:bob-cli-releases-ride-a-daily-train`. It changes
no bob-cli, bob-plugins, or Bob Mac Capture code, no `Cargo.toml` and no `CHANGELOG.md`,
and adds no grammar or JSON contract change.

### Verified against the live system while planning (bob 0.8.0)

- The chezmoi source `home/dot_config/bob/config.yml` is byte-identical to the applied
  `~/.config/bob/config.yml`. It is a plain file, not a `.tmpl`. `types:` holds 7 types
  (BUILD yellow, CHORE magenta, FIX red, MEET blue, PLAN auto, READ green, WRITE
  violet). `capture.type_leads` sets leads for BUILD, FIX, PLAN, READ, and WRITE. PLAN
  resolves muted because it is in `plan.exempt`, so the free palette slots are exactly
  **orange and aqua**.
- A temp copy with the target edits, passed through `BOB_CONFIG_FILE`, gave:
  - `bob types list` shows `9 configured`, `ARCH orange · config`, and
    `TEST aqua · config · lead "E2E test"`, with no collision warnings.
  - `bob capture-complete -c 2 -f json -- '#t'` auto-applies TEST (`#test `, lead
    insertion `E2E test `).
  - `'#a'` auto-applies ARCH (`#arch `, no lead).
  - `'#c'`, `'#b'`, and `'#f'` still auto-apply CHORE, BUILD, and FIX.
  - `bob capture --dry-run` stores `[type:: TEST]` and `[type:: ARCH]`.
- Nothing in the code contradicted the report. No bob-cli doc or memory note lists
  Bryan's configured vocabulary, so nothing else goes stale.

## Requirement adjustments (from the report, adopted as the baseline)

1. **ADJUSTED: `ARC` becomes `ARCH`.** `ARC` is a homonym (story arc, geometry,
   archive). `ARCH` is the standard shorthand. It is four letters like PLAN, READ, MEET,
   and TEST, and keeps the same one-key `#a`. The gloss is unchanged.
2. **ADJUSTED: `#a` types no lead by default.** It does not type `Improve` (see decision
   `arch_lead`). Leads are opt-in per type, and CHORE and MEET already have none.
3. **ADJUSTED: markers are lowercase.** `#t` expands to `#test …`, which stores
   `[type:: TEST]`. Obsidian type ink still shows `#TEST`. The ALL-CAPS
   `#TEST E2E test ` spelling in the task is cosmetic, and matching it would need code
   changes.
4. **ADJUSTED: scope is config plus verification only.** There is no code, no grammar
   bump, and no release.
5. **ADDED: `#t` and `#a` are today's convenience, not a contract.** A future T- or
   A-type silently turns the shortcut into two keys. Verify the shortcut now, but do not
   record it anywhere as a durable guarantee.
6. **ADDED: no CLEAN type.** Adding it would cost `#c` its one-key CHORE (CHORE would
   need `#ch`, CLEAN `#cl`), and CLEAN would share a hue because the palette is full.
   Code cleanup is ARCH; vault and admin cleanup is CHORE. Bryan resolves the open "Add
   new `#CLEAN` task type!" task against `^test-and-arc`.
7. **ADDED: one-line boundaries as YAML comments** beside the new `types:` entries.
8. **ADDED: pair TEST with the existing `verified by` complete label** for acceptance
   passes.
9. **ADDED: a review gate around 2027-01-08** with explicit kill criteria (decision
   `review_reminder`).

## Report open questions this plan settles itself

The plan format allows at most five reviewer decisions. The report's other four open
questions are fixed here at the report's recommended default. Each one is a one-line
change later if Bryan disagrees.

- **CLEAN:** not added (adjustment 6 above).
- **Colors:** TEST aqua, ARCH orange. TEST shares days with warm BUILD (yellow) and FIX
  (red), so it takes the cool hue. ARCH is rarer, so it absorbs orange's overlap with
  warning chrome. Swapping them is a one-line config edit.
- **Mac `#` menu viewport:** unchanged. At 9 types, the _empty_ `#` menu scrolls by one
  row because `taskTypeVisibleRows = 8` in bob-mac-capture. Typed prefixes and one-key
  expansion are unaffected. Bumping it is a review follow-up.
- **`task_type: ARCH` defaults on structural `sase_better_*` notes:** not in the first
  apply. Revisit after a week of real `#a` use.

## Implementation

### 1. Edit the chezmoi config

Open the `chezmoi` linked repo with `/sase_repo` and read its `AGENTS.md`. Edit
`home/dot_config/bob/config.yml` there. Never edit `~/.config/bob/config.yml` directly.
Keep each block in alphabetical order.

With all defaults, the two blocks end up as:

```yaml
capture:
  # ...existing clipboard_history line and type_leads comment unchanged...
  type_leads:
    BUILD: Build
    FIX: Fix
    PLAN: Plan
    READ: Read
    TEST: E2E test
    WRITE: Write

types:
  ARCH: orange # reshape how it works, not what it does: unify, consolidate, migrate, split
  BUILD: yellow
  CHORE: magenta
  FIX: red
  MEET: blue
  PLAN: auto
  READ: green
  TEST: aqua # verify shipped behavior by hand: E2E, acceptance, bug bash
  WRITE: violet
```

Add one or two short lines to the existing `# Task types:` header comment above
`types:`:

- All eight palette slots are now taken (PLAN stays muted as exempt), so the next
  colored type shares a hue.
- ARCH is a trial until about 2027-01-08. If it goes unused,
  `bob types rename ARCH BUILD` folds it back in one commit.

The decisions change these blocks as follows:

- **`arch_now: defer`:** omit the ARCH line and the ARCH trial comment.
- **`arch_lead: simplify` / `improve`:** add `ARCH: Simplify` or `ARCH: Improve` under
  `type_leads`.
- **`test_lead`:** set `TEST:` to `E2E test`, `Verify`, or `Test`.

Bob's strict validation drops the whole `types:` block on any error, so the edit must be
exact. Step 2 catches mistakes before anything is committed.

### 2. Verify the edited source before committing

Point bob at the edited source file without touching the applied config. Use
`BOB_CONFIG_FILE=<chezmoi checkout>/home/dot_config/bob/config.yml`.

```bash
bob types list            # 9 configured; ARCH orange · config; TEST aqua · config · lead "E2E test"; no warnings
for k in t a b c f m p r w; do bob capture-complete -c 2 -f json -- "#$k"; done
                          # each has auto_apply to the matching type; #t carries lead insertion "E2E test "; #a has no lead
bob capture --dry-run -- '#test E2E test re-parent from capture panel'   # [type:: TEST]
bob capture --dry-run -- '#arch Unify shared capture libraries'          # [type:: ARCH]
```

Under `arch_now: defer`, expect `8 configured` and `#a` to stay unconfigured. If any
check fails, fix the YAML and rerun before going further.

### 3. Commit, then apply on apollo, athena, and the Mac

The chezmoi `AGENTS.md` requires `chezmoi update -a --force` after the commit lands.
Running it from an uncommitted tree applies nothing new. Finish steps 4–6 first: staging
this monitor and running `/sase_final` are the turn's last actions.

1. Hand the apply-and-verify step to `/sase_monitor` so it runs after the host commits
   and pushes the chezmoi change. Finish with an explicit `commit` decision for the
   chezmoi repo in `/sase_final`.
2. The monitored command runs `chezmoi update -a --force` locally (apollo), then over
   SSH on `athena` and `mac` (tailnet aliases). On each host it then runs
   `bob types list` and checks for `9 configured` (or the count the decisions imply).
3. The Mac is best-effort: it is offline unless its lid is open or a roost session is
   active. If it cannot be reached, report that it converges on its next local
   `chezmoi update -a`. Do not fail the change for it.

### 4. Review reminder (decision `review_reminder`)

When `review_reminder` is true, run `bob capture --dry-run` first, then capture for
real. Use one task routed to `@bob` with `#plan`, scheduled with `%s<N>`, where N is the
number of days from the run date to 2027-01-08. `%s` takes a day count, not a date. The
title or child bullets state the kill criteria:

- ARCH used on fewer than ~3 days per `bob types list -a`: run
  `bob types rename ARCH BUILD`.
- The `E2E test` lead keeps getting deleted: switch it to `Verify` or drop it.
- ARCH tasks keep getting re-filed as BUILD or FIX: drop ARCH and keep TEST.
- Both survive: consider the follow-ups below.

Under `arch_now: defer`, the reminder covers only the TEST lead.

### 5. Coder retypes (only when `retype_open_tasks` is `coder`)

- **`retype_open_tasks: coder`:** for each candidate listed in step 6, use `bob query`
  to confirm it is still open, has no live Task Link under today's open Pomodoros, and
  is neither scheduled nor blocked. Only then edit its `[type:: …]` field by hand (add
  one when the type is inherited). Leave every other candidate for Bryan. Never retype
  with a whole-item capture (`@route:id #test`): it links the task into today and strips
  future schedules. Leave `done/` and hidden historical names (VERIFY, CLEANUP) alone.

### 6. Final report to Bryan

The coder cannot drive the Mac panel or make Bryan's GTD calls, so the final response
hands these back to Bryan:

- **Mac panel acceptance pass:**
  - `#t` gives `#test E2E test ▌`. Backspace peels the lead, then the marker. Return
    stays consumed while the lead is untouched.
  - `#a` gives `#arch ▌`.
  - `#c` still one-keys CHORE.
  - The empty `#` menu scrolls by one row at 9 types (expected; see the settled
    questions above).
- **Retype candidates**, re-checked as still open (under `retype_open_tasks: bryan`,
  retype them with the Task Card `t` stage):
  - TEST: `bob ^e2e-extract-inline-prose`, `sase_pre_blog ^e2e-test-agent-history`, the
    sase task "E2E test new `%hold` directive!", `sase_more_agent_clis ^glm-5-3`, and
    `sase_pre_blog ^verify-footprint`.
  - ARCH: the three `[type:: FIX]` fields in `bob_split_big_files`.
- **The CLEAN task** in `bob.md` ("Add new `#CLEAN` task type!", currently `[?]`):
  cancel or supersede it with a link to `^test-and-arc`.
- **Optional:** link `^test-and-arc` to `^theme-descs` (`bob_better_type_descs`), which
  this change makes more valuable.
- **Usage pattern:**
  - Capture a verifier as `#t <what> @route ~~route:feature|"verified by"`. It creates
    the TEST task, completes the feature, and moves its dependents.
  - When a TEST task finds a bug, file a FIX and keep the TEST task closable.
  - Same-session checks stay inside the BUILD or FIX task.
  - Watch item: the first real `verified by` capture once reported the completed
    feature's struck link as `moved BUILD → FIX (struck)`. Glance at it.
- **Boundary cheat-sheet:**
  - BUILD: a new capability, including "Improve X" polish.
  - FIX: something failed.
  - TEST: a by-hand verdict that shipped behavior works.
  - ARCH: simpler structure with behavior preserved.
  - CHORE: vault and admin upkeep.
- Bryan closes `^test-and-arc` himself after the Mac pass.

## Out of scope

- bob-cli code, docs, `Cargo.toml`, `CHANGELOG.md`, and releases.
- bob-plugins.
- Bob Mac Capture, including its `#` menu viewport.
- SASE memory or agent-instruction changes. None are needed: no note lists the
  configured vocabulary.
- Mass backfill or rewriting history.
- A `[^]` verify status. It was cancelled, and statuses stay derived
  (`decisions:task-status-is-derived`, `decisions:task-lanes-are-sticky`).
- Marking either type `plan.exempt`.

## Follow-ups (after the ~2027-01-08 review, only if both types survive)

- Bump `taskTypeVisibleRows` from 8 to 9 in bob-mac-capture (one line; needs the
  exact-SHA macOS CI watch).
- Add `task_type: ARCH` defaults on genuinely structural `sase_better_*` notes.
- Add a one-paragraph TEST/ARCH boundary to `docs/task-types.md` through the normal docs
  flow.

## Acceptance

- The chezmoi `home/dot_config/bob/config.yml` has the decided `types:` and `type_leads`
  entries, with boundary and trial comments. The commit touches no other file.
- Before commit, against the edited source:
  - `bob types list` reports the expected configured count with config hues and no
    warnings.
  - `#t` and `#a` auto-apply TEST and ARCH (true for today's vocabulary, not a durable
    contract). Under `arch_now: defer`, only `#t`.
  - Every other configured initial (`#b`, `#c`, `#f`, `#m`, `#p`, `#r`, `#w`) still
    auto-applies its type.
- The staged apply monitor runs after the chezmoi commit lands. It reports the new
  configured count on apollo and athena, and on the Mac too unless the Mac is noted as
  unreachable.
- The final response carries the Mac acceptance checklist, the re-checked retype
  candidates, the CLEAN-task resolution, and the review-reminder outcome.
