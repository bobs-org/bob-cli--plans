---
tier: tale
title: Fix `%f` so it always writes `@foo:bar` as `@foo^bar`
goal:
  A `%f` / `%f0` capture never links its new task into today's Pomodoros; a new-task `:`
  link is written as `^`.
size: medium
decisions:
  ready_lane:
    ask:
      Should `%f0` also write a new-task `@route:id` as `@route^id` (fresh Ready,
      unlinked) instead of refusing?
    choices:
      negate:
        "`%f0` drops the `:` link too and creates fresh Ready; its link refusal stays
        only for `*`"
      refuse:
        Only `%f` drops the link; `%f0` plus a new-task `:` link keeps refusing with
        "use `%f`"
    default: negate
    why:
      The task says `%f` always negates the `:`, and `%f0` is the same directive's Ready
      lane.
    answer: negate
  decision_record:
    ask:
      Add a decisions-web record that `%f`/`%f0` write a new-task `:` link as `^` and
      refuse its link modifiers?
    memory:
      - decisions
    default: false
    answer: false
proposed_by: bbugyi200.athena.1lo
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 13:23:21
status: wip
---

# Fix `%f` so it always writes `@foo:bar` as `@foo^bar`

Bob task `^fix-f-directive` (in `~/bob/bob.md`): "Fix the `%f` directive so it always
negates the `:` in `@foo:bar` (i.e. treats it as `@foo^bar`)!"

Governing decisions: `decisions:fresh-confirms-at-birth` (`%f` creates fresh Next with
"no Today link"), `decisions:capture-task-directives-are-line-owned`,
`decisions:capture-sigils-say-where-what-how`, `decisions:mac-capture-is-a-thin-client`,
and `decisions:bob-cli-releases-ride-a-daily-train` (commit marking).

## Current behavior

These were checked with `bob capture --dry-run --no-clip` (bob 0.8.0) on the live vault:

| Draft                                                          | Today                                                                                                                                                                 |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@bob:zz Probe %f`                                             | Writes `- [*] #task Probe [fresh:: D] [created::D] ^zz` **and** links `[[bob#^zz]]` under a Pomodoro in today's daily note (`→ new Pomodoro BUILD`, plan budget line) |
| `@bob^zz Probe %f`                                             | Same task line, no link. This is the target behavior                                                                                                                  |
| `Probe @bob:zz %f`, `%f Probe @bob:zz`                         | Links, like the first row                                                                                                                                             |
| `@bob` header + `- Probe :zz %f` list bullet                   | Links (a list bullet's ` :id` is `@route:id`)                                                                                                                         |
| `@bob:zz Probe %f0`                                            | Refuses: "`%f0` keeps the task Ready, but this link makes it Next — use `%f`"                                                                                         |
| `@bob:zz#build Probe %f`                                       | Links under BUILD                                                                                                                                                     |
| `@bob:zz=x Probe %f`                                           | Closes the running Pomodoro and links the new task as WIP                                                                                                             |
| `@bob:zz= Probe %f`                                            | Tries to start a session (fails only because one is already running)                                                                                                  |
| `@bob:zz Probe` (body, ID already exists) with or without `%f` | Duplicate-block-ID refusal, the same as `^`                                                                                                                           |

The `docs/capture.md` "Fresh tasks" section states the current, unwanted behavior: "`%f`
composes with … a new `@route:id` link (the link owns Next and Today, so a later unlink
does not drop the row into NEW)".

**Precedent to mirror.** `%z` snooze already does this rewrite. In `plan_capture_item`
(`src/native/capture/plan.rs`, the "Reuse ordinary task construction" block), a new-task
`CaptureKind::Pomodoro { block_id, .. }` becomes
`CaptureKind::TaskWithBlockId { block_id }`. `%z` also refuses the link-only modifiers
with "drop one of them" copy (`snooze_start_conflict_error`,
`snooze_close_conflict_error`, and `snooze_session_conflict_error` in
`src/native/capture_language/snooze.rs`). `@bob:zz Probe %z1500` already writes the task
with no link and reports JSON `kind: "task"`.

## Target behavior

A **new-task `:` link** is `CaptureKind::Pomodoro` with a non-empty body: a parent-line
`@route:id`, or a list bullet's trailing ` :id`. When the owning line carries `%f` (and
`%f0` under `ready_lane = negate`), this item is written byte-for-byte the way the same
draft with `^` in place of `:` would be written:

- The task line is the same: status, `[fresh::]`, `[created::]`, and `^id`. There is no
  Task Link, no Pomodoro creation, and no plan-budget link. Human output has no
  `→ … Pomodoro` or `would link` lines. JSON reports `kind: "task"` with no `pomodoro_*`
  link fields, exactly as `@route^id … %f` reports today.
- Dependencies (`&`), `*` blocks, `~` relations, `%c`, `#type`, `%o`, and derived
  Blocked `[?]` behave exactly as they do for `^`.
- `#<pomodoro>`, `=<X>`, or `=x` on that `:` link only make sense with the link, so they
  refuse instead of being dropped silently. This mirrors `%z`. Checks run in snooze's
  order (start, then close, then name), with one copy per modifier. Suggested wording:
  `` `%f` writes `@route:id` as `@route^id`, so it cannot be combined with `=<X>`; drop one of them ``
  (the typed `%f` / `%f0` token, and `=x` / `#<pomodoro>` for the other two). The
  refusal must run before any session or Pomodoro planning. Today `@bob:zz= Probe %f`
  fails with "active timed Pomodoro" first; after this change it must show the fresh
  refusal.
- These stay unchanged: an existing-task `:` link with no body (`@cash:bench %f` keeps
  the Alt+F existing-task refusal); project-note captures (`%f` keeps refusing); `%f` /
  `%f0` with `%s` / `%p` / `%z`; and every non-`:` shape.

> [!decision] ready_lane = negate `@bob:zz Probe %f0` writes
> `- [ ] #task Probe [fresh:: D] [created::D] ^zz` (fresh Ready) with no link.
> `fresh_policy::reject_ready_promotion` loses its `has_new_task_link` parameter, which
> would be dead, and keeps only the Next-promoting `*` check. Its doc comment and both
> callers are updated. `%f0` with `#<pomodoro>` / `=<X>` / `=x` on a `:` link refuses
> like `%f`.

> [!decision] ready_lane = refuse Only `%f` rewrites. `%f0` plus a new-task `:` link
> keeps today's refusal ("this link makes it Next — use `%f`"), so
> `reject_ready_promotion` and its callers are unchanged. The modifier refusal applies
> to `%f` only, because `%f0` already refuses the bare link.

## Implementation

1. **Shared policy** (`src/native/freshness/fresh_policy.rs`). Add
   `reject_link_modifiers(fresh_token, has_start, has_close, has_pomodoro_name) -> Option<String>`
   with the copy above. Both the writer and the completion probe use it, so the wording
   cannot drift. Apply the `ready_lane` decision to `reject_ready_promotion`.
2. **Writer** (`src/native/capture/plan.rs`, `plan_capture_item`). Next to the `%z`
   rewrite, before `plan_capture_item_inner` (whose `%f` eligibility block then sees
   `TaskWithBlockId` → `CaptureShape::NewTask`): when `parsed_item.parsed.fresh` is set
   (and is the lane the decision covers), the kind is
   `CaptureKind::Pomodoro { block_id, pomodoro_name, start, close, .. }`, and the body
   is non-empty, refuse through `reject_link_modifiers`, or else set
   `kind = CaptureKind::TaskWithBlockId { block_id }`. Add a short comment that cites
   the `%z` precedent and the "no Today link" claim. Under `negate`, simplify the `%f0`
   promotion check in `plan_capture_item_inner` (`has_pomodoro_link` goes away).
   Typed-item batches (`plan_capture_batch_from_items`, used by the relation gesture and
   `--pull-in`) and list fan-out also reach `plan_capture_item`; confirm this while
   testing.
3. **Completion** (`src/native/capture_complete/directives.rs`, the
   `token.starts_with("%f")` refusal block). For a new-task `EditorMode::PomodoroTask`
   item (non-empty body), disable the `%f` / `%f0` rows with
   `reject_link_modifiers(token, item.pomodoro_start.is_some(), item.pomodoro_close.is_some(), item.section.is_some())`.
   For this mode, the snooze editor code treats `section` as the Pomodoro name. Apply
   `ready_lane` to the `%f0` `has_new_task_link` check.
4. **capture-parse stays lexical.** Do not change editor modes, spans, diagnostics, or
   `GRAMMAR_REVISION`. `capture-parse` keeps reporting `pomodoro_task` with
   `pomodoro_route` / `pomodoro_block_id` spans for `@route:id … %f`. This follows how
   `%f` already works: existing-task `%f` refusals appear only in the writer and
   completion, never in capture-parse. Bob Mac Capture needs no change. Its live preview
   is `bob capture --dry-run`, its task-creating mode sets treat `task` and
   `pomodoro_task` the same, and none of its fixtures combine `%f` with `:`.
5. **Help and docs** (route: behavior change → contract/reference).
   - `src/native/capture/cli.rs` `%f` help paragraph: add one sentence. A new-task
     `@route:id` (or list ` :id`) is written as `@route^id`, with no Task Link, and
     `#<pomodoro>` / `=<X>` / `=x` on it refuse. Then run `just docs-gen` so
     `docs/reference/cli/capture.md` regenerates.
   - `docs/capture.md` `#fresh-tasks`: replace the "composes … with a new `@route:id`
     link (the link owns Next and Today…)" clause with the new rule, the modifier
     refusals, and the `%z` parallel. Update the `%f0` sentence to match `ready_lane`.
     Keep the directive table row "`%f` … no Today link" true; optionally add "(a `:`
     link writes as `^`)".
   - `docs/reference/capture-syntax.md` `#percent-fresh`: add one line and one example,
     such as `bob capture '@cash:call-bank Call the bank %f'` → written as
     `@cash^call-bank`.
   - Check `docs/freshness.md` (the capture stamping row near line 676) for wording that
     implies `%f` links; edit it only if it does.
6. **Tests.**
   - `tests/cli/capture/fresh.rs`: reuse the jobs-note + daily-note fixture style from
     `tests/cli/capture/snooze.rs` (`Authored @jobs:chosen %z21`). Assert that
     `@jobs:new-id Fix sink %f` writes the same note bytes as
     `@jobs^new-id Fix sink %f`, leaves today's daily note unchanged, and reports JSON
     `kind == "task"` with `fresh_lane == "next"`. Cover leading and trailing `:` marker
     positions; a list bullet (`@jobs` header + `- Fix sink :new-id %f`); `%f0` per
     `ready_lane` (writes fresh Ready `[ ]`, or keeps refusing); refusals for
     `#<pomodoro>`, `=`, and `=x` (asserting the fresh copy is shown, not the session
     error, while a Pomodoro is running); `@cash:bench %f` still showing the Alt+F
     refusal; and `--dry-run` matching the real write. Update
     `fresh_ready_promotion_conflict_uses_parent_copy` only if `ready_lane` changes what
     it covers (its `*` case must keep refusing).
   - Unit tests in `fresh_policy.rs` for `reject_link_modifiers` (each modifier, the
     token in the copy, and `None` when there is no modifier).
   - `src/native/capture_complete/tests/directives.rs`: a new-task
     `@jobs:new-id Fix sink %f` keeps the `%f` / `%f0` rows enabled (or `%f0` disabled
     under `refuse`). `@jobs:new-id=x Fix sink %f` disables both, with the modifier
     reason. The existing `@jobs:later %f` existing-task test stays as it is.
7. **Memory** (only if `decision_record` is accepted). Use `/sase_memory_write` to add a
   decisions-web strand, for example
   `sase/memory/decisions/fresh-writes-colon-links-as-carets.md`, in the existing record
   format: Applies to / Claim / Why / Cost / Reopens when / Evidence. Then run
   `sase memory init`. For Evidence, cite Bob task `^fix-f-directive` and the
   implementing commit. Link `[[decisions:fresh-confirms-at-birth]]`. Do not mark that
   older record superseded, because nothing in it is retired.

## Commit

Use one Conventional Commit marked as a CLI contract break, because some previously
accepted drafts now write differently or refuse. For example,
`fix(capture)!: write a fresh @route:id capture as @route^id`, with a `BREAKING CHANGE:`
footer that lists the `:`-with-`%f` rewrite and the new `#<pomodoro>` / `=<X>` / `=x`
refusals. Do not touch `Cargo.toml` versions or `CHANGELOG.md`.

## Verification

- `cargo test --test cli capture::fresh`, `cargo test --test cli capture::snooze`,
  `cargo test --test cli capture::lists`, and `cargo test --lib capture_complete` +
  `--lib fresh_policy` while iterating; then `just check` (fmt, clippy gate, full
  workspace tests).
- `just docs-gen` followed by `just docs-check`.
- Manual smoke test with the freshly built binary
  (`cargo run -q -- capture --dry-run --no-clip …`). `@bob:zz Probe %f` must print
  exactly what `@bob^zz Probe %f` prints, with no `would link` block.
  `@bob:zz=x Probe %f` must print the fresh refusal.
