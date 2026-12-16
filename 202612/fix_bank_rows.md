---
tier: tale
title: Keep bank row amounts visible in Obsidian Live Preview
goal:
  Show the complete transaction amount exactly once on every waiting and acknowledged
  row, even after moving the cursor, without changing the note.
size: small
proposed_by: bbugyi200.apollo.ja
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-16 08:20:29
status: wip
---

# Keep each bank transaction amount visible exactly once

## What needs fixing

In `bob.md#^fix-bank-rows`, the screenshot `img/20261216_081117.png` shows the December
15 block in Obsidian Live Preview. The cursor is on the blank line above eight waiting
rows. The first four show only a literal `$` before the payee. The next four and nearby
checked rows show an extra `$` before the aligned amount. All eight waiting rows have
complete dollar amounts in the month note. Fix the display without changing any note
bytes. Use synthetic data for tests and screenshots.

This is one focused change in **bob-plugins**. Open it with `/sase_repo` and
`sase repo open bob-plugins -r "Fix Live Preview bank row amounts"`. Work at the
returned path and follow its `AGENTS.md`. Leave the CLI, row grammar, import, reports,
day totals and vault data alone. Preserve
`decisions:bank-hub-is-path-canonical-never-area` by keeping this under the existing
month-note gate. The taskless `bank.md` hub and Setup stay unchanged.

## Diagnosis

In `plugins/bob-ledger-tools/src/241p-plugin-bank-marks.js`, `buildBankMarkDecorations`
replaces the complete amount with a `BankAmountWidget`, then protects literal dollars
from math rendering. Its coverage check reads `add.spec.replace`. The test double in
`scripts/test-ledger-tools-bank-marks.cjs` invents that flag. The locked
`@codemirror/view` 6.44.2 returns a decoration where it is undefined.

A read-only probe using the real CodeMirror packages found overlapping amount and
one-character dollar replacements on all eight synthetic waiting rows, including after
moving through four rows and back out. For a plain `$61.20`, a full traversal visits a
dollar widget and then the amount widget over the digits. On cursor exit CodeMirror sees
the first dollar as unchanged and starts the amount diff **after** it. This explains the
duplicate and gives a concrete mechanism to test for the missing digits. Verify the
visible result as well as the ranges.

## Implementation and regression coverage

1. After `npm ci`, reproduce the overlap in the bank marks test suite. Exercise the
   plugin with real `Decoration`, `WidgetType` and `RangeSetBuilder` from the locked
   dependencies, retaining the Obsidian harness. Inspect both the initial set and the
   incremental updates from `createBankMarkExtension`. Use a day heading, a blank line
   and eight adjacent waiting rows with category fields, imported IDs, repeated payees
   and amounts, and two subscription links. Walk the cursor down the first four rows,
   then back to the blank line. Assert per source line that each unselected row has
   exactly one replacement covering the whole amount, with the expected formatted text
   and no overlapping dollar replacement. Use `RangeSet.compare` on a plain unsigned row
   to verify that leaving the row refreshes the leading dollar along with the digits.
   Confirm the test fails on the old build.
2. In the source fragment, track the nonempty replacement intervals actually emitted for
   **this row**. A local helper can append the decoration and record its bounds
   together. Exclude line decorations and zero-width insertions. Emit a
   `BankDollarWidget` only for a dollar outside those intervals. Avoid inspecting
   CodeMirror implementation flags or scanning previous rows. Keep the same additions
   for the initial builder and incremental refresh. Preserve token caching, selection
   reveal, existing widgets, alignment and inflow color.
3. Cover checked and waiting rows, signed, bold and grouped amounts, and notes
   containing dollars using the existing bank fixtures. The caption owns dollars within
   its span. On a selected row or with marks off, keep the raw editable digits and
   protect each exposed dollar once. Verify restoration after selection changes,
   scrolling out and back, and toggling marks. Preserve Source mode, Reading view, code
   fences, incomplete stubs and ordinary math outside bank rows.
4. Strengthen the Live Preview check in `scripts/obsidian-bank-ui-e2e.cjs` and its
   helper as needed. In the scratch vault, check visible text on each target editor line
   before and after cursor movement. Fail on a lone dollar, a second leading dollar, a
   hidden amount or a wrong value. Include a checked row and a waiting row the cursor
   just left, plus a waiting row it never touched. Scope checks to the amount prefix so
   a note can contain other dollars. Verify unchanged source bytes across navigation.
   Keep the offline self-test useful with positive and negative examples.

## Verification and delivery

Run `npm run build` to regenerate the committed entrypoint. Never edit `main.js` by
hand. Run the focused checks from the plugin repository.

```sh
node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-bank-marks.cjs scripts/test-obsidian-bank-ui-e2e.cjs
npm run validate
npm run docs:check
npm test
```

Where Obsidian and Xvfb are available, run
`xvfb-run -a node scripts/obsidian-bank-ui-e2e.cjs` and inspect the scratch-vault result
after the cursor leaves the rows. If unavailable, report that limitation separately from
the real CodeMirror and offline test results. Review the diff, then run
`bob plugins sync` from the linked checkout per its deployment instructions. Follow its
protected-deploy recovery procedure if necessary. Never force an overwrite.
