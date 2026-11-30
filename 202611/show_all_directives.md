---
tier: tale
title: Show every directive in the % completion menu
goal:
  Bob Mac Capture's CAPTURE AS menu shows every directive row Bob returns, Item and Task
  groups, without clipping.
size: medium
decisions:
  inapplicable_rows:
    ask:
      Should the `%` menu also list directives that cannot apply to the current line, as
      disabled teaching rows?
    choices:
      hide:
        Mac sizing fix plus bob-cli docs; a task line shows 8 rows, a bare-URL item 4
      teach:
        Bob also returns all nine rows, disabling the inapplicable ones; adds Rust,
        tests, docs
    default: hide
    why:
      The bug is a clipped viewport; Bob already sends every applicable row by tested
      design
    answer: hide
proposed_by: bbugyi200.apollo.gk.2
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 09:39:52
status: wip
---

# Plan: Show every directive in the `%` completion menu

Task: `^show-all-directives` in `~/bob/bob.md` (`[type:: FIX]`), "Show all directives in
`%` completion!", with screenshot `img/20261130_071407.png`.

## Problem and verified root cause

The screenshot shows the Capture Panel (Bob Mac Capture) with this draft:

```
x=read2=!

Expand `.` to `*` for bulk work logs! @bob:dot-to-star-bulk-work %
```

The CAPTURE AS menu shows the ITEM rows `%c`, `%n`, and `%t` (disabled), then an empty
TASK header at the bottom edge. The five task directives are below the fold.

**Bob is correct.** Running
`bob capture-complete --all-tasks --cursor <end> --format json -- <draft>` on that draft
returns context `directive`, grammar 37, and eight rows: `%c %n %t` (group `item`)
followed by `%f %s %z %p %o` (group `task`). `%l` is omitted because the item is not a
bare-URL reference, which is the documented and tested behavior.

**The Mac clips the rows.** In `Sources/BobMacCapture/CapturePanelView.swift`, the
completion list is framed at `.frame(maxHeight: completionViewportHeight)`. For every
context except `task_type` and the place menus, that is
`CapturePanelLayout.completionViewportHeight = completionRowHeight (48) × completionVisibleRows (5) + 12 = 252 pt`.
Each directive row is three lines tall (about 59 pt: token and name, summary, detail).
The CAPTURE AS title, the ITEM and TASK headers, and the footer also take space, so only
about three rows fit. Commit `07afec41` ("feat(capture): present % task directive
groups, fresh tint, and snooze rows") added the TASK group, which took the menu from at
most four rows to at most nine. The viewport was never resized.

The same cap also clips the Stage-2 menus, which use the same `directive` context. For
example, `%s` returns nine presets (`%s` … `%s30`), `%p` returns four, and `%f` returns
two. This fix covers them too.

### Governing decisions

- `decisions:mac-capture-is-a-thin-client`: Bob authors every directive row: which rows
  appear, their order, text, groups, and disabled reasons. The Mac only presents them.
  No Swift change may add, drop, reorder, or rewrite directive rows.
- `decisions:capture-task-directives-are-line-owned`: one `%` menu teaches every "how"
  answer. Its stated motivation includes that the old dialect "hid three directives from
  the `%` menu". A clipped TASK group defeats that goal.
- `decisions:capture-percent-o-writes-off`, `decisions:fresh-confirms-at-birth`, and
  `decisions:capture-sigils-say-where-what-how`: these define the directive set the menu
  lists (`%c %n %t %l` item; `%f %s %z %p %o` task).
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`. This change breaks no CLI or JSON contract, so no commit takes `!`.

## Acceptance

1. On a task line, a bare `%` shows every row Bob returns with no scrolling on an
   ordinary screen (visible height of 800 pt or more). That means the CAPTURE AS title,
   the ITEM group, the TASK group with `%f %s %z %p %o`, and the footer.
2. Stage-2 directive menus also fit, including `%s` with nine presets.
3. The list caps and scrolls only when the screen budget cannot hold the whole menu.
   Ctrl-N, Ctrl-P, and arrow selection still scroll the selected row into view.
4. Every other completion context keeps exactly today's height: the generic five-row
   viewport, `task_type`, place menus, the record generic-completion fallback, Pomodoro,
   and the rest.
5. Docs in both repos describe the full menu.

## Changes

### 1. bob-mac-capture: size the CAPTURE AS menu to its content

Open the linked repo with `/sase_repo` (`sase repo open bob-mac-capture -r "…"`) and
read its `AGENTS.md` first.

Files:

- `Sources/BobMacCapture/CapturePanelView.swift`, which holds `CapturePanelLayout`, the
  `CapturePanelView.completionViewportHeight` computed property, and
  `CompletionList.scrollBody`.
- New and updated tests under `Tests/BobMacCaptureTests/`.
- `docs/capture-panel.md`.

Steps:

1. **Pure height policy.** Add a pure, unit-testable height policy for the directive
   menu. It can be a static function on `CapturePanelLayout` or a small struct in the
   style of `CanceledDraftStashPickerHeightPolicy`.
   - **Natural height.** Use the measured height of the menu's scroll content: title,
     group headers, every row, footer, and padding.
   - **First-frame estimate.** Until a measurement lands, use a row-count and
     header-count estimate. Use a named directive-row constant of about 60 pt plus the
     existing header and padding values. This stops the first frame from opening at 252
     pt and then jumping.
   - **Ceiling.** Derive the ceiling from the screen:
     - Start from `availableScreenHeight − 2 × panelScreenMargin`.
     - Subtract
       `CapturePanelContentHeightPolicy.nonEditorChromeHeight(footerHeight:hasAuxiliary: true)`
       and the measured editor height.
     - Never go below the legacy `completionViewportHeight`.
     - When no screen is known (headless tests, a panel not yet placed), use
       `panelMaximumContentHeight` in place of the screen height.
   - **Result.** Return `min(natural, ceiling)`. A short menu stays short: a one-row
     `%o` or `%t` Stage-2 menu must not grow to 252 pt. The list frame stays a
     `maxHeight`, so shrinking behaves as it does today.
2. **Route the directive context.** In `CapturePanelView.completionViewportHeight`, send
   `model.completionResponse?.context == "directive"` to the new policy. Keep the
   existing alias-tip addition (`aliasTipHostHeight`). Leave the `task_type`,
   place-menu, and generic branches unchanged.
   - The `recordShowsGenericCompletionFallback` placement uses
     `CapturePanelLayout.completionViewportHeight` directly. Leave it alone unless it
     can host the directive context. Check this, and if it can, route it through the
     same policy so both placements agree.
3. **Measure the content.** In `CompletionList.scrollBody`:
   - For the directive context only, render the rows in an eager `VStack` instead of the
     `LazyVStack`. The directive menu holds at most nine rows, and a lazy stack may not
     lay out rows that are offscreen, so its measured height can come up short. Keep the
     section titles, row views, and `.id(row.index)` exactly as they are.
   - Measure the scroll content (stack plus footer) with `onGeometryChange`. Publish the
     value to wherever the policy reads it, for example a stored
     directive-menu-content-height on `CapturePanelModel`, or a binding from
     `CapturePanelView`.
   - Write the value only on a pixel-rounded change, the same way
     `updateMeasuredAuxiliaryContentHeight` does, so there is no publish loop.
   - Clear the value when the completion closes or leaves the `directive` context, so a
     stale height never sizes another menu.
4. **Keep scroll-to-selection.** Keep `proxy.scrollTo(index, anchor: .center)` working
   for the capped case.
5. **Alias tip.** `CapturePanelModel.aliasTipFitsPanelBudget` assumes the legacy list
   height. Check whether an alias tip can show beside a `directive` menu. If it can,
   have the budget use the same directive height. If it cannot, leave it and say so in a
   comment.
6. **Row content stays Bob's.** Do not change row content, order, tint, grouping, or the
   per-row "CAPTURE AS" context label. The fix is purely the viewport.

Tests (Swift):

- **Pure policy tests.** Put these in a new `CaptureDirectiveMenuLayoutTests.swift`, or
  next to `CaptureTaskTypeDesignTests`. Cover:
  - A natural height under the ceiling comes back unchanged.
  - A natural height over the ceiling is capped to the ceiling.
  - The no-screen fallback.
  - The pre-measurement estimate for eight rows and two group headers is greater than
    252 pt.
  - A one-row menu stays at or below the legacy viewport.
  - `CapturePanelLayout.completionViewportHeight` is still 252 and still sizes the
    generic context.
- **Menu fits test.** Use the existing fixture
  `Tests/Fixtures/directive-complete-task-groups.json` (`%c %n %t %f %s %z %p %o`). With
  it installed on a `CapturePanelModel` and a tall `availableScreenHeight`, assert that
  the resolved directive viewport height is at least the menu's natural content height,
  so no row needs scrolling.
  - If you host the view, render `CompletionList` at width 430 and assert that the `%o`
    row's frame lies inside the viewport.
  - Also cover a nine-row Stage-2 `%s` menu. Build its candidates in the test if no
    fixture exists.
- **Small screen test.** With a small `availableScreenHeight`, the viewport caps to the
  ceiling, and selecting the last row keeps it reachable through `scrollTo`.
- **Optional render.** A light and dark `RenderFixtureWriter` PNG of the full task-group
  menu would match the existing design-test pattern.

Docs: in `docs/capture-panel.md`, find the "Inline completion" bullet that begins "A
bare `%` opens the CAPTURE AS menu". Add one sentence:

- The menu grows to show every row Bob returns. That includes the Item and Task groups
  and Stage-2 menus such as `%s`'s nine presets.
- It scrolls only when the screen cannot fit it.
- Other completion menus keep the five-row viewport.

Run `just docs-check` in bob-mac-capture.

### 2. bob-cli: document the whole `%` menu

`docs/capture.md` describes only part of the menu today. Fix two places, and verify the
exact order against `stage_one_candidates` in
`src/native/capture_complete/directives.rs` and the test
`bare_percent_opens_ordered_directive_menu_with_no_initial_selection` before writing.

1. **The `directive` context paragraph.** It begins "A bare `%` opens the `directive`
   context." and currently lists only the Item rows. Rewrite it so it states each of
   these facts:
   - **Item group.** The Item group comes first: Clip (`%c`), Pomodoro note (`%n`),
     Template (`%t`), then Listen (`%l`) only on a bare-URL reference item.
   - **Task group.** A Task group follows: Fresh (`%f`), Schedule (`%s`), Snooze (`%z`),
     Priority (`%p`), Off-clock (`%o`). It appears only when all three hold:
     - The query is empty.
     - The draft has no template directive.
     - The item creates a task or targets an existing one.
   - **Row fields.** Rows carry the additive `group` (`item` or `task`) and `kind`.
   - **Stage 2.** A typed letter filters the rows. `%f`, `%s`, `%p`, and `%o` open their
     Stage-2 rows. `%z` uses the `snooze` context.
   - **Unchanged facts.** Keep the paragraph's existing facts about `token`, `name`,
     `summary`, `detail`, `disabled_reason`, replacement, `cursor_after`, and the
     clipboard never being read.
2. **The token-table row for a bare `%`.** It currently reads "Incomplete directive: add
   `%c`, `%n`, `%t`, `%l` or write `\%`…". Make it list all nine directives, matching
   `incomplete_directive_error()` in `src/native/capture_language/directive.rs`
   (`%c %n %t %l %s %z %p %f %o`).

Run `just docs-check`. The commit is `docs(capture): …`. There is no Rust behavior
change in bob-cli under `hide`.

> [!decision] inapplicable_rows = teach Under `teach`, bob-cli also changes
> `stage_one_candidates` in `src/native/capture_complete/directives.rs` so that an
> empty-query bare `%` always returns all nine directives in the order Item
> `%c %n %t %l`, then Task `%f %s %z %p %o`.
>
> - `%l` is always emitted. Off a bare-URL reference item it is disabled with a
>   Bob-authored reason, for example "`%l` queues a bare-URL reference with audio; this
>   item is not one."
> - The Task rows are always emitted. When the item is not a task-directive target, or a
>   template directive is present, each row is disabled. Use the reason
>   `task_directive_refusal` already authors where it has one. Otherwise use one shared
>   reason, for example "Task directives configure the task a line writes; this item
>   writes no task." or "A template can't take task directives here."
> - Disabled rows keep `replacement: ""` and `cursor_after` at the replacement start,
>   like every existing disabled row.
> - Typed-letter filtering and Stage 2 are unchanged.
> - Update the tests in `src/native/capture_complete/tests/directives.rs`:
>   - Invert and rename `non_task_items_omit_the_task_group_from_the_bare_percent_menu`.
>   - `bare_percent_opens_ordered_directive_menu_with_no_initial_selection` now expects
>     nine tokens, with `%l` disabled.
>   - Adjust `url_directive_menu_offers_listen_with_config_status`.
>   - Confirm `shell_completion_exposes_safe_directive_rows_under_directives_group`
>     still exposes only safe, enabled rows to shell completion.
> - Document the disabled teaching rows in the same `docs/capture.md` paragraph.
> - Commit as `feat(capture): …` with no `!`, because the rows are additive and the wire
>   shape is unchanged.
> - The Mac needs no extra code, because it already renders disabled rows. Its static
>   fixtures stay valid. Regenerate `Tests/Fixtures/directive-complete-*.json` with
>   `Scripts/generate-directive-fixtures.sh` only if a Mac test asserts a live-Bob row
>   list that changed.

## Verification

bob-cli:

- `just docs-check`.
- Under `teach`, also run `cargo test capture_complete` and `just check`. If the repo's
  usual gate differs, use `just all`.

bob-mac-capture (per its `AGENTS.md`):

1. Never land Swift you have not compiled.
2. Run `just portable-check`. If `swift` is missing on this host, run it on athena.
3. `portable-check` cannot type-check `Sources/BobMacCapture*` or
   `Tests/BobMacCapture*`. Because both change here, compile a scratch copy on the mac:
   - rsync without `.build` and `.git`.
   - Run `Scripts/bundle.sh`, then `just typecheck-tests`.
   - Delete the copy.
   - Never use Bryan's checkout or `just install` there.
   - If the mac is offline, say in the final report that the macOS targets are
     unverified.
4. Before landing, run `Scripts/macos-ci-check` from bob-mac-capture to gate on macOS
   CI.
5. After every push, watch the exact-SHA macOS run to green with `/sase_monitor`.
6. Format only the lines you change (`.swift-format`: 4-space indent, 100 columns).

Manual check for Bryan on the Mac:

1. Type the screenshot's draft and end with a bare `%`.
2. The menu should show ITEM `%c %n %t` and TASK `%f %s %z %p %o` with no scrolling.
3. `%s` should show all nine schedule presets.

## Out of scope

- Changing directive row content, row height, tint, or the redundant per-row "CAPTURE
  AS" label.
- Making the TASK group rank above the ITEM group on task lines.
- Any Obsidian plugin change. This `%` menu is only in Bob Mac Capture.
- Version or CHANGELOG edits, which belong to the release train.
