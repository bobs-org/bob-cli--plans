---
tier: tale
title: Pull-In card counts requirement rows so successors stay on screen
goal:
  A Pull-In card mixing requirements and successors opens tall enough to show every row
  up to the cap.
size: medium
decisions:
  row_cap:
    ask:
      Should the six-row cap make room for every header above the first six rows, so
      short cards never scroll?
    choices:
      walk:
        Cap at the first six rows plus their headers and folds; cards with six or fewer
        rows never scroll
      header:
        Keep one header plus six rows; mixed cards with five or six rows still scroll
        slightly
    default: walk
    why:
      Mixed requirement + successor cards always have 2+ headers, so a one-header cap
      hides a successor
    answer: walk
proposed_by: bbugyi200.athena.1im
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-01 14:16:53
status: wip
---

# Pull-In card: give requirement rows height so successors stay on screen

## Verdict

**Confirmed.** When one card shows both requirements and successors, it opens too short.
Requirement sections come first, so they take the room that should go to the successors,
which end up below the fold. A card with only requirements is worse: its list is about
one header tall.

The bug is in Bob Mac Capture's presentation layer, not in bob-cli. bob sends every
requirement row (in the `requirements` groups) and every offer (in `unblocked`). The Mac
card draws all of them, but it sizes its scroll viewport from a count that leaves the
requirement rows out. Under [[decisions:mac-capture-is-a-thin-client]] the fix belongs
only in the Mac renderer. No bob-cli, capture-grammar, or JSON contract change is
needed.

## Root cause

The height comes from `CapturePullInChoiceHeightPolicy` in
`Sources/BobMacCapture/CapturePullInChoiceView.swift` (bob-mac-capture). Its
`init(choice:)` sets

```swift
rowCount: choice.rows.count,
```

`CapturePullInChoiceState.rows` holds only ordinary offer rows and muted still-blocked
rows (see `CapturePanelModel.openPullInChoice`). Requirement rows live in
`outcomes.requirementRows`, and `CapturePullInChoiceState.sections` sorts them into
`CapturePullInChoiceSection.requirementRows`. Those sections come first
(`return reqSections + ordered`). The policy does count the requirement _section
headers_, because `sectionCount = sections.count`, and it counts their folds. It never
counts the requirement _rows_.

Then the view pins the list with
`ScrollView { … }.frame(height: policy.listViewportHeight)`, and the preview fixture
does the same with `.frame(height:).clipped()`. The panel's
`max(policy.idealHeight, measuredAuxiliaryContentHeight)` can't make up the difference:
the measured height is the card itself, already pinned to the policy's viewport. Nothing
else ever adds the missing rows.

This dates from bob-mac-capture `7006f3e7` ("render requirement branches"). That commit
added the `ForEach(choice.visibleRequirementRows(in:))` row loop and a new
requirement-header height rule, but it never changed the height policy.

Worked example with the shipped constants (padding 6, header 28, tall header 48, row
44). Bob's requirement groups always carry `why`, so the requirement header is tall.
Take 2 requirements and 2 hand-off successors:

- policy: `12 + 2·28 + 20 + 2·44` = **176pt**, counting only the 2 offer rows
- actual: `12 + 2·28 + 20 + 4·44` = **264pt**
- the viewport is 176pt, so it holds the requirement header (48), both requirement rows
  (88), and the successor header (28). That leaves about 6pt of the first successor, and
  **both successors sit below the fold**. This is exactly the reported symptom.

With 3 requirements only, the policy gives `12 + 28 + 20` = 60pt, so only the header
shows. The existing `requirement-pull-in-*` design fixture in
`CapturePullInRequirementCardTests.testRenderPendingDroppedAndCarriedRequirementRows`
draws that clipped card.

There are two smaller ways the policy and the view disagree:

1. **Header height rule is duplicated.** `CapturePullInSectionHeader.headerHeight` makes
   a requirement header tall when `caption != nil || requirementHistory != nil`. The
   policy counts tall headers only when `caption != nil`. Today's bob always sends
   `why`, so this doesn't fire yet. Still, it is the same kind of drift as the main bug:
   two copies of one rule.
2. **The cap reserves room for one header.** `maxListHeight` and `minListHeight` allow
   `padding + one header (+ caption delta if any section has a caption) + N rows`. A
   mixed card always has at least two headers. So even with the row count fixed, 3
   requirements + 3 successors (`12 + 56 + 20 + 264 = 352`) would still be clipped at
   `12 + 48 + 264 = 324`. That hides most of the last successor. This is the `row_cap`
   decision.

## Governing decisions

- [[decisions:unblocked-tasks-are-offered]]: every would-be successor is offered for
  explicit selection with no offer cap. A successor you can't see unless you scroll
  works against that. The fix keeps every row reachable and visible when the card opens.
- [[decisions:task-reqs-are-met-with-their-task]]: the successor card checks every
  Pending requirement once, at a managed Done, and requirement sections come before
  offers. This plan keeps that order and those semantics. It changes only sizing.
- [[decisions:mac-capture-is-a-thin-client]]: the fix stays in the Mac presentation
  layer. bob-cli is not touched.

## Changes (bob-mac-capture only)

Open the `bob-mac-capture` linked repo through `/sase_repo` before reading or editing
it. First read its `AGENTS.md`, which has the compile, format, and CI rules restated
under Verification.

### 1. One header-height rule

In `Sources/BobMacCapture/CapturePullInChoice.swift`, give `CapturePullInChoiceSection`
one source of truth for its header height, for example `var headerHeight: CGFloat`.
Requirement sections are tall when `caption` or `requirementHistory` is present.
Ordinary sections are tall when `caption` is present. Tall is
`CapturePanelLayout.pullInKeepMovingHeaderHeight`; otherwise it is
`pullInSectionHeaderHeight`. Make `CapturePullInSectionHeader` in
`CapturePullInChoiceView.swift` read it instead of keeping its own copy. The `layout`
constants already live on the `CapturePanelLayout` extension at the top of the view
file, and both files are in the `BobMacCapture` target.

### 2. Count what the card draws

Rework `CapturePullInChoiceHeightPolicy` so it is built from per-section layout, not
loose counts. For each section in `choice.sections` (display order, unfiltered,
uncollapsed, matching what the card draws on open), record:

- `headerHeight` (from step 1)
- fold height: `pullInFoldRowHeight` when `foldText != nil`
- row count: `section.rows.count + section.requirementRows.count`. Each offer, muted,
  and requirement row is a fixed `pullInRowHeight`.

`listContentHeight` is `2·padding + Σ(header + fold + rows·rowHeight)`, plus the
reason-field, recall-band, and link-band terms, which stay unchanged.

The policy must keep these properties:

- It stays fixed at open. Filtering, collapsing a group, and staged Drop/Carry folds
  (`outcomes.requirementFolds()`) must not change the policy. Base it on
  `section.requirementRows`, not `visibleRequirementRows(in:)`.
- It stays `Equatable`, because tests compare policies before and after a filter or
  collapse.
- The `(sectionCount:foldRowCount:rowCount:…)` memberwise init is used only inside this
  file. Replace it or adapt it freely.

### 3. The cap: `row_cap`

> [!decision] row_cap = walk `maxListHeight` is the height of the list's leading prefix
> through its sixth row (`pullInMaxVisibleRows`), in display order: `2·padding`, plus
> every header and fold line met along the way, plus the rows. `minListHeight` uses the
> same walk through `pullInMinVisibleRows`. When the content has fewer rows than the
> target, the prefix is the whole content. Keep
> `listViewportHeight = min(listContentHeight, maxListHeight)`. A card with six or fewer
> rows then shows every row with no scrolling. A longer card opens showing exactly its
> first six rows under their headers. Content with no rows, such as every row filtered
> out, comes to `2·padding + headers`.

> [!decision] row_cap = header Keep today's `maxListHeight` / `minListHeight` formulas
> (one header plus N rows), except that the caption delta should read whether the
> _first_ section has a tall header, using step 1's rule. Steps 1 and 2 still fix the
> reported bug for small mixed cards. Mixed cards with five or six rows still scroll
> slightly.

Either way, `minimumVisibleHeight` and `idealHeight` keep their current shapes. The
panel's existing ideal/minimum negotiation in `CapturePanelView` still handles short
screens. Don't touch it.

### 4. Tests

In `Tests/BobMacCaptureTests/` (`CapturePullInRequirementCardTests.swift` already has
`makeReq` / `makeGroup` / `makeState` helpers that take ordinary rows), add:

- **Regression for the report.** 2 requirements (one owner, Bob copy with `why`) plus 2
  `hand_off` offers: `listContentHeight == 2·padding + tallHeader + header + 4·row`, and
  `listViewportHeight == listContentHeight`, so nothing needs scrolling.
- **Requirement-only.** 3 requirements: content `== 2·padding + tallHeader + 3·row`, and
  the viewport equals the content.
- **History-only requirement header.** A group copy with `why: nil` (empty) and
  `history` set counts its header as tall. Also assert
  `section.headerHeight == pullInKeepMovingHeaderHeight`.
- **Cap.** Under `walk`: 3 requirements + 3 offers gives viewport `==` content. 4
  requirements + 4 offers gives the viewport
  `2·padding + tallHeader + 4·row + header + 2·row`, and the minimum gives the prefix
  through 2 rows. Under `header`, assert the one-header cap instead.
- **Stability.** Filtering (`updateFilter("zzz")`), collapsing a requirement section,
  and staging a requirement Drop or Carry that folds descendants (nested `path` rows)
  all leave the policy equal to the one computed at open.
- **Drift guard.** For a mixed state with no filter, `listContentHeight` equals
  `2·padding + Σ(section.headerHeight + fold + (visibleRows(in:).count + visibleRequirementRows(in:).count)·row)`.
  If a future row type is drawn but not counted, this fails.
- **Fixture.** Next to the existing requirement-only fixture, render one mixed
  requirements + successors card (`previewMode: true`), named for example
  `requirement-and-successor-pull-in-<width>`. It goes through the same
  `RenderFixtureWriter` loop over widths and appearances, so the CI artifacts show the
  whole card.

The existing tests in `CapturePullInChoiceTests` (`one`, `mixed`, `twenty`, budgeted,
reason-editor, and the relation-caption policy test) must pass unchanged. Under `walk`,
`twenty`'s first six rows all sit in its leading `hand_off` section, so its one-header
expectation still holds. If one of them does need a change, explain why in the commit
message.

No `docs/` change is needed. The docs never describe the card's height, and the mounted
docs site has a size budget.

## Verification

Follow bob-mac-capture's `AGENTS.md`:

1. `just portable-check`. On a host without Xcode this can't type-check
   `Sources/BobMacCapture*` or `Tests/BobMacCapture*`, which is where every change here
   lives, so also do step 2.
2. Best effort: compile a scratch copy on the mac (rsync without `.build`/`.git`, then
   `bundle.sh` and `just typecheck-tests`, then delete the copy). Never use Bryan's
   checkout or `just install`. If the mac is offline, say in the final report that the
   macOS targets are unverified.
3. Before landing, run `Scripts/macos-ci-check` from the repository.
4. After every push, watch the exact-SHA macOS GitHub Actions run to green with
   `/sase_monitor`, covering Lint Swift formatting, Build, Test, and Bundle. Format only
   the lines you change, following `.swift-format` (4-space indent, 100 columns).

## Out of scope

- bob-cli: it already sends every requirement row and every offer, and its `bob capture`
  text card is not size-limited. bob-cli's daily release train
  ([[decisions:bob-cli-releases-ride-a-daily-train]]) is not involved.
- The idle `pullInPreviewSummary` in `CapturePanelView`. It is an unpinned `VStack` that
  already lists every requirement row and every offer.
- Panel-level screen-height clamping, and the reason/recall/link band heights.
