---
tier: epic
title: Quiet spellcheck for the capture panel
goal: 'The Mac capture panel underlines likely typos in the draft and fixes the nearest
  one with Command-semicolon, while macOS never rewrites a draft and Return captures
  exactly as it does today.

  '
decisions:
  text_replacements:
    ask: Should Capture stop macOS text replacements in the draft editor?
    default: true
    why: One was seen turning 7 typed characters into 17, and Snipstop covers the
      need.
    answer: true
  marks_at_launch:
    ask: Should spelling marks be on or off when this ships?
    choices:
      enabled: New setting starts on; you see dots the first time you mistype
      disabled: New setting starts off; you turn it on in Settings
    default: enabled
    why: Vault words land first, which cut wrong marks to about one every two days.
    answer: enabled
  recipe_text:
    ask: Should text inside SASE recipes be checked too?
    default: false
    why: Recipes mix prose with commands, and agents cope with typos.
    answer: false
  pause_mark:
    ask: Should the word at the caret get a mark when you pause on it?
    default: false
    why: Only 2 of 20 real typos were the last word, and Command-semicolon still covers
      it.
    answer: false
  record_decision:
    ask: Record a decision that spelling marks are advisory and never change a draft?
    default: false
    memory:
    - decisions
    answer: false
phases:
- id: underlines
  title: Drafts stay as typed, and editor underlines really show
  depends_on: []
  size: medium
  description: 'underlines: in bob-mac-capture, turn off macOS rewriting in the draft
    editor and move every editor underline to the SwiftUI type that is actually drawn
    and cleared.'
- id: words
  title: bob lists the words worth checking
  depends_on: []
  size: medium
  description: 'words: in bob-cli, add the shared word splitter and the always-present
    spelling.words byte ranges to capture-parse, with the contract, tests, and lane
    bench.'
- id: lexicon
  title: bob lists the words your vault already uses
  depends_on:
  - words
  size: small
  description: 'lexicon: in bob-cli, add the read-only capture-lexicon command, built
    on the same word splitter, listing words found in three or more notes.'
- id: marks
  title: Red dots, the status hint, and the setting
  depends_on:
  - underlines
  - words
  - lexicon
  size: medium
  description: 'marks: in bob-mac-capture, check bob''s words with the macOS spell
    checker, apply the vault-word guard, and paint dots plus one status hint behind
    one setting.'
- id: strip
  title: The Command-semicolon strip, fixes, and Learn
  depends_on:
  - marks
  size: medium
  description: 'strip: in bob-mac-capture, add the one-row strip that fixes the nearest
    typo as one undo step and can learn a word or take that back.'
- id: menu
  title: Right-click always offers the fixes
  depends_on:
  - strip
  size: small
  description: 'menu: in bob-mac-capture, make a right-click on a marked word offer
    the same fixes and Learn at the top of the macOS menu.'
proposed_by: bbugyi200.athena.bob-cli-19k.plan
proposed_with: claude/opus
parent_bead: bob-cli-19k
decided_by: reviewer
decided_via: telegram
create_time: 2026-12-28 11:36:53
status: done
bead_id: bob-cli-19k.1
---

- **PROMPT:** [prompts/202612/capture_panel_spellcheck.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202612/capture_panel_spellcheck.md)
- **BEAD:** [bob-cli-19k.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-19k/bob-cli-19k.1.md)

<!-- sase:links:start -->

## Links

| Relation     | Artifact                                                                                       | Why                                                                                     |
| ------------ | ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| derives-from | [research:202612/capture_panel_spellcheck_design/capture_panel_spellcheck_design__final.md][1] | Its recommended design, requirement changes, and measurements are this plan's baseline. |

[1]:
  https://github.com/bobs-org/bob-cli--research/blob/HEAD/202612/capture_panel_spellcheck_design/capture_panel_spellcheck_design__final.md

<!-- sase:links:end -->

# Quiet spellcheck for the capture panel

Likely typos in a capture draft get a red dotted underline. `⌘;` opens a one-row strip
that fixes the nearest one. Nothing is corrected for you, and Return captures as it does
now.

The design comes from the lead research report,
`research:202612/capture_panel_spellcheck_design/capture_panel_spellcheck_design__final.md`.
Its Figure 1 is the visual target. That report was written after this work was
requested, so Bryan has not necessarily reviewed it.

## What you will see

```text
Ask teh dentist abuot the crown @health#Teeth %p1
    ···         ·····
2 possible typos · ⌘; to fix                         Discard  [Capture]
```

After `⌘;`:

```text
abuot → [about ↩]  abbot 2  abut 3                     Learn 0   1 of 2
↩ fix · ⌘; next · esc close                          Discard  [Capture]
```

| Key                | Action                                                                 |
| ------------------ | ---------------------------------------------------------------------- |
| `⌘;`               | Open the strip for the nearest typo, looking back from the caret first |
| `Return`, `Tab`    | Use the selected fix, close the strip, put the caret back              |
| `1`, `2`, `3`      | Use that fix                                                           |
| `←` `→`, `⌃P` `⌃N` | Change the selection                                                   |
| `⌘;` again         | Go to the next typo                                                    |
| `0`                | Learn the word; press again to undo                                    |
| `Esc`, `⌃[`        | Close the strip                                                        |
| Anything else      | Close the strip and act as normal                                      |

## Requirement changes

The task was one line. These come from the report, except the last two, which are mine.

- **Added:** macOS stops rewriting the draft (`text_replacements`).
- **Added:** the underline bug `bead:bob-cli-12n` is fixed first. Some dashed and dotted
  underlines will then show for the first time.
- **Added:** words your vault already uses are not marked, with a guard for common
  typos.
- **Limited:** the main draft only, spelling only, in the checker's current language. No
  event notes, filters, card fields, grammar, or language picker.
- **Dropped:** an Ignore button. Leaving a mark alone already ignores it.
- **Added here:** `1` also takes the first fix. Otherwise it would type a 1 into the
  draft.
- **Added here:** with the setting off, `⌘;` still works on demand, as it does in other
  Mac apps.

## Checked against the code

- **The Mac painter mixes two underline types.** `CapturePanelModel.paintHighlighting`
  uses a bare `.single` in two places and `NSUnderlineStyle` in the rest, and
  `clearEditorHighlightAttributes` clears only the AppKit one. `SaseEditorPaint.paint`
  uses dotted `NSUnderlineStyle`. This matches the report.
- **Two code comments say the opposite of what was measured,** and so does the fix
  suggested in the body of `bob-cli-12n`. Its `+1` evidence is right: SwiftUI's key is
  drawn and AppKit's is dropped.
- **The painter already holds during input-method typing and range selection**
  (`holdsPaint`, `paintDeferredHighlighting`), so marks get that for free.
- **`⌘;` is free,** and it is the usual macOS spelling shortcut. The Edit menu has no
  Spelling item.
- **The status line already gives SASE messages the `Ready` slot.** Those keep priority.
- **One break from habit:** other optional `capture-parse` fields are left out when
  empty. `spelling` is always sent, so the app can tell "no words" from "bob is too
  old". Tests that compare whole parse JSON need updating.

## Rules for every phase

- **The app stays a thin client** (`decisions:mac-capture-is-a-thin-client`). bob
  decides which bytes are words. The app never scans the draft for prose.
- **Latency** (`decisions:capture-keystrokes-have-latency-budgets`). Nothing here starts
  a process on a keystroke or grows with the vault. A lane more than 20% slower blocks
  landing.
- **Marks are advisory** (following `decisions:similar-tasks-are-a-settled-heads-up`).
  Return is never intercepted unless the strip is open. No badge, sound, or warning
  before capture.
- **Closing keys** follow `decisions:q-and-ctrl-bracket-mirror-esc`. Focus stays in the
  draft while the strip is open, so `q` types a letter under that record's text-field
  exception.
- **Releases** (`decisions:bob-cli-releases-ride-a-daily-train`). The JSON change only
  adds, so it needs no `!`. Never edit versions or `CHANGELOG.md`.
- **Mac phases** follow that repository's `AGENTS.md`: `just portable-check`, a scratch
  typecheck on the Mac, `Scripts/macos-ci-check` before landing, and
  `Scripts/macos-ci-check --landed` after every push, the last two through
  `/sase_monitor`. Tests use a fake checker and never touch the real Mac dictionary.
- **bob phases** run `sase tool run check`. Docs changes also run `just docs-check` in
  the repository they touch.
- **Overlap:** `bob-cli-15n.4` is open and edits the same painter for TODO marks. Rebase
  on current master before starting a Mac phase, and keep its paint order and tests
  intact.

## underlines

Repository: `bob-mac-capture`. Worth shipping even if nothing else does.

1. **Stop autocorrect.** Add `.autocorrectionDisabled(true)` to the draft `TextEditor`
   in `CapturePanelView.swift`. Also set `isAutomaticSpellingCorrectionEnabled`,
   `isContinuousSpellCheckingEnabled`, and `isGrammarCheckingEnabled` to false in
   `CaptureEditorTextConfiguration.configure`. Both are needed: with the flags alone,
   SwiftUI turned autocorrect back on after typing. Smart quotes stay as they are.
2. **Stop text replacements** by setting `isAutomaticTextReplacementEnabled` to false in
   the same place.

   > [!decision] text_replacements = no Leave `isAutomaticTextReplacementEnabled` alone.
   > Autocorrect and grammar still go off.

3. **One underline helper.** Give the editor one small type that owns every underline:
   its pattern, its color, and how to clear it. It writes SwiftUI's `Text.LineStyle` and
   clears with `nil`. Use it for links and other underlined categories, the
   new-notebook-section dots, the unconfigured-theme dashes, draft-link endpoints,
   template errors, and SASE recipe errors. Remove the two comments that recommend the
   AppKit type.
4. **Reserve red dots for spelling.** Change SASE recipe errors and warnings from dotted
   to dash-dot, in their current red and orange.
5. **Test the real text view.** Existing underline tests read `model.attributedDraft`,
   which is how this bug survived. For each underline, drive the live `TextEditor` (see
   `livePanel` in `CaptureLiveTodoHostedTests`) and assert on the `NSTextView`'s storage
   that the line appears and then clears when its reason goes away.
6. **Docs:** `docs/keyboard.md` (Editing the draft), `docs/capture-panel.md`,
   `docs/sase-recipes.md`.

**Done when:** every underline above shows and clears in the live text view; after
typing in the live editor the correction flags are still off; and the `bob-cli-12n`
failure no longer reproduces.

## words

Repository: `bob-cli`. No vault read, no new process.

**Contract.** `bob capture-parse -f json` always adds this, last in the object:

```json
"spelling": { "words": [[4, 7], [16, 21]] }
```

Each pair is a zero-based, half-open UTF-8 byte range of the unmodified `input`, in
order, never overlapping, never crossing a line break. No words gives `"words": []`.
`schema_version` stays 1 and `grammar` stays 65, because the capture language does not
change. Terminal output does not mention it.

**How words are found**

1. Decide each `SpanKind` with an exhaustive `match`, so a new kind cannot compile
   without choosing.
2. Blank every non-prose span with same-length filler. Do this first: two `~~` relations
   on one line would otherwise look like struck text.
3. Mask what is left with `MaskedLine` from `src/native/task_todos/mask.rs`, widening
   its visibility or moving it rather than copying it.
4. Split what remains with one new word splitter that the `lexicon` phase also calls.

| Included                                                  | Left out                                                       |
| --------------------------------------------------------- | -------------------------------------------------------------- |
| Text no span covers: titles, bullets, notes, requirements | Every marker, route, ID, type, tag, directive, and URL span    |
| `drawer_bullet` titles                                    | `#name` drawer and section shortcuts                           |
| `pomodoro_close_log_summary` (Work Log text)              | Code, comments, struck text, inline fields, trailing block IDs |
| `relation_label` and `wikilink_alias`                     | Link targets, headings, and `((` queries                       |
| The text of `[text](url)`                                 | The URL part                                                   |
| `record_field_value` when the field's kind is `text`      | Every other field kind                                         |
|                                                           | Template placeholders and row values                           |
|                                                           | SASE recipes                                                   |

> [!decision] recipe_text = yes Also include `sase_block_payload` text. Still leave out
> code, any chunk starting with `#`, `%`, `+`, or `@`, and everything the word rules
> below reject.

**What counts as a word**

- Take each run without spaces, and trim punctuation and emphasis marks from both ends.
- Skip the whole run if it holds a digit, `_`, or an inner `/ \ @ # : . = ~ ^ | < >`. So
  `foo_bar`, `p95`, `main.rs`, `and/or`, and `note:id` are skipped.
- Skip words in capitals (`API`, `TODO`) and words with an inner capital (`iPhone`).
- Split at hyphens and dashes, and drop hyphenated parts shorter than three letters
  (`re-`, `x-`).
- Keep inner apostrophes, straight or curly (`don't`), but leave a final `'s` out of the
  range.
- Skip one-letter words and words with letters outside the Latin script. Accents are
  fine, whether composed or combining.

**Tests.** Use the 38 sample drafts in
`research:202612/capture_panel_spellcheck_design/capture_panel_spellcheck_design__cdx.md`
as fixtures (read it with `sase artifact read`). This plan was written without comparing
them to the tables above. Where a sample disagrees, the tables win; name each such
sample in the phase notes. Also cover templates, bulk drafts, CRLF, emoji, combining
accents, unfinished markers, and a property test that every range lands on character
boundaries and overlaps no excluded span.

**Speed.** Run `scripts/dev/bench_capture` before and after on athena and on the Mac for
`parse-plain`, `parse-typed`, `parse-link`, and `parse-transfer`, plus one draft of
about 2,000 characters. Record the numbers in `docs/develop/capture-performance.md`.

**Docs:** a "Spelling words" section beside "TODO marks" in `docs/capture.md`, and the
`capture-parse` row in `docs/reference/json-capture.md`.

**Done when:** the fixtures and property test pass, and no benched lane is more than 20%
slower.

## lexicon

Repository: `bob-cli`. Read `cli_rules.md` and `docs.md` in SASE memory first.

Add `bob capture-lexicon`, read-only, in the capture protocol section beside
`capture-related`:

```text
bob capture-lexicon [-b|--bob-dir DIR] [-f|--format human|json] [-m|--min-notes N]
```

```json
{
  "ok": true,
  "schema_version": 1,
  "min_notes": 3,
  "count": 2,
  "words": ["pydantic", "vimium"]
}
```

- **Words** are lowercase, unique, sorted, and appear in at least `N` notes (default 3).
  Count notes, not uses.
- **Splitting** uses the `words` splitter and mask. Skip frontmatter and fenced code.
- **Notes** are ordinary Markdown, including `done/`, skipping dot-directories,
  `_conflicts`, `_generated`, and `_templates`. Skip an unreadable note with a warning
  on stderr.
- **No cache.** The app calls this about once a day, so scan in parallel like
  `bob stats`. Reuse that reader instead of adding a third one.
- **Registration:** runner, completion kinds, help fixtures, the install smoke check in
  the `justfile`, `mkdocs.yml`, `docs/capture.md`, `docs/reference/json-capture.md`, and
  `just docs-gen`.

**Done when:** tests cover counting, folding, exclusions, `-m`, and an empty vault. On
the real vault, record the word count, time, and size in the phase notes. The report
counted 10,371 words; explain a result more than 20% away. A run on the Mac should take
under 5 seconds.

## marks

Repository: `bob-mac-capture`. Uses `spelling.words` and `capture-lexicon`.

**Checking**

- Put `NSSpellChecker` behind a small protocol: check a word, suggest, learn, unlearn,
  language.
- Pass the checker's current language with every call. One word is too little text for
  macOS to detect a language.
- **Remember answers by word and language, never by position.** A late answer then
  cannot mark the wrong text.
- Known answers paint in the same pass as bob's colors. New words are checked right
  after, in slices of at most 5 ms, so a long paste never stalls typing. Repaint only if
  a new word is wrong.
- Check one word at launch to start the spell service, whose first reply takes about 250
  ms.
- When the panel opens, forget only the "wrong" answers, so a word learned in another
  app clears.

**Vault words**

- Load `capture-lexicon` at launch, once a day, and when the bob executable or vault
  folder changes. Keep the last good list if a refresh fails.
- **No list, no marks.** Before the first list arrives, or when bob lacks `spelling` or
  `capture-lexicon`, show nothing and report no error.
- A word macOS does not know is fine if it is in the list, compared in lowercase.
- **The guard:** still mark it when it has six or more letters and macOS's first
  suggestion is one edit away with the same first letter. A swap of two neighbouring
  letters is one edit. Work this out once per word and remember it.
- **Check the guard on the Mac** with a small script over the real list. The report's
  version held back 120 words. If this one holds back more than 150, stop counting a
  swap as one edit.

**Painting**

- Red dots through the `underlines` helper, painted last. A word that already has an
  underline keeps it.
- No mark on the word at the caret, using the same rule as unconfigured themes
  (`caretIsInName`: start and end both count as inside).

  > [!decision] pause_mark = yes Also mark the word at the caret 1.5 seconds after the
  > last edit. The next edit in that word clears it.

- **Status hint:** `1 possible typo · ⌘; to fix` or `2 possible typos · ⌘; to fix`,
  counting only marks on screen, only where the line would otherwise say `Ready`. SASE
  messages keep priority.
- VoiceOver reads the hint when it reaches the status line. It is not announced on each
  change, and marks are never read out.

**Setting:** Settings › Spelling, **Check spelling while typing**, starting on. Off
hides the dots and the hint at once.

> [!decision] marks_at_launch = disabled The setting starts off. Everything else is the
> same.

**Also:** a signpost around checking and painting, a fixture generator like
`Scripts/generate-live-todo-fixtures.sh`, `fake-bob` support for `capture-lexicon`, and
updates to `docs/settings.md`, `docs/capture-panel.md`, and `docs/protocol.md`.

**Done when:** live-editor tests show dots on `teh` and `abuot` in the sample draft;
URLs, code, routes, IDs, and recipes never get one; dots survive a repaint and clear
when the word is fixed; and nothing paints during input-method typing or a range
selection. With an old bob, the panel looks and behaves as it does today.

## strip

Repository: `bob-mac-capture`. The model is the Similar tasks strip, whose keys live in
`CaptureKeyCommandRouter`.

**Opening**

- `⌘;` works in the main draft only. Cards, prompts, and pickers keep their keys. It
  closes an open completion menu and drops Similar tasks focus. Ignore key repeats.
- Go through typos at or before the caret first, nearest first, then those after it.
  This order drives `1 of 2` and `⌘;` again, which wraps. The word at the caret counts,
  even with no dot.
- If bob has not yet answered for the current draft, wait for that answer and then open.
  Any other key cancels the wait.
- With no typos, the status line says `No typos found`. If the word list or checker is
  not ready, it says `Spelling is not ready yet`, never "no typos".

**The row**

- One line between the draft and the preview, so it never covers the text: the wrong
  word struck through, an arrow, up to three fixes with keycaps, `Learn 0`, and
  `1 of 2`. The word being fixed gets a soft red wash in the draft. Match Figure 1 in
  light and dark.
- When space is short, drop the third fix, then the second, before shortening a word.
- The status line reads `↩ fix · ⌘; next · esc close`. Discard and Capture stay where
  they are.
- Load suggestions only now, for this word. With none, show `No suggestions` and Learn;
  Return then only closes the strip.
- Follow Increase Contrast and Reduce Motion. VoiceOver reads the word, its fixes, and
  the selection.

**Applying a fix**

- First confirm that the draft and the bytes at the range are unchanged. If not, change
  nothing and close the strip.
- Go through the existing native edit path (`nativeEditForOrdinaryInsertion`,
  `applyNativeRewriteEdit`), so the fix is one `⌘Z` that also brings the caret back.
- Put the caret back at the same place in the text, shifted by the change in length. A
  caret inside the word goes to its end.
- Close the strip. Do not jump to the next typo, or a Return meant to capture could
  apply a second fix.
- **Holding a key must never fix and then capture.** After the strip takes Return, Tab,
  or a digit, swallow repeats of that key until a fresh press.

**Learning**

- `0` adds the word to the macOS dictionary, and the row changes to
  `snipstop · Learned for every Mac app · Undo 0`. `0` again removes it and brings the
  fixes back. Any other key closes the row.
- Hiding the panel, clearing the draft, or capturing closes the strip.

**Docs:** a "Spelling keys" section in `docs/keyboard.md`, and `docs/capture-panel.md`.

**Done when:** router and live-editor tests cover every key in the table above, held
Return, a stale draft, no suggestions, Learn and undo, IME typing, and `⌘Z` restoring
text and caret.

## menu

Repository: `bob-mac-capture`. macOS offers fixes on right-click only sometimes: 6 of 28
fresh test editors on the first click.

- In the panel's existing mouse monitor, find the word under a right-click or
  Control-click. If it is not marked, pass the event on untouched.
- For a marked word, take the text view's own menu for that event, add any missing fixes
  and Learn at the top, show it, and consume the event. Never list a fix twice.
- Do not replace SwiftUI's text view delegate.
- Choosing a fix runs the same code as the strip, with the same draft check, single
  undo, and caret rule.

**Done when:** tests cover a marked word, an unmarked word, a menu that already has the
fixes, and a draft that changed while the menu was open. Update `docs/capture-panel.md`.

## Landing

The land agent:

1. Runs the check below against the landed code, and lists anything only Bryan can
   confirm by hand. No agent or researcher has tested this in the running app.
2. Closes `bob-cli-12n`, citing the `underlines` commit.
3. Records the return on the sponsoring bead **before** closing this epic:

   ```bash
   sase bead return bob-cli-19k -o done \
     -s "Capture underlines likely typos and Command-; fixes the nearest one; nothing is corrected for you" \
     -v "In Capture type: Ask teh dentist abuot the crown. Two words get red dots. Cmd-; then Return fixes abuot, one Cmd-Z undoes it, and Return captures" \
     -e <this epic's plan ref or URL> \
     -e research:202612/capture_panel_spellcheck_design/capture_panel_spellcheck_design__final.md
   ```

> [!decision] record_decision Also add one decision strand, "Capture spelling marks are
> advisory and never change a draft", through `/sase_memory_write`, citing the landed
> commits and the report.

**How Bryan checks it,** after updating bob and the app on the Mac:

1. Type `Ask teh dentist abuot the crown`. Two words get red dots.
2. Press `⌘;` then Return. `abuot` becomes `about`, and the caret is back at the end.
3. Press `⌘Z` once. `abuot` is back.
4. Right-click `teh`. The fixes are at the top of the menu.
5. Type one of your macOS text-replacement shortcuts and a space. It stays as typed.
6. Press Return with dots showing. The capture goes through as usual.

## Not in this epic

- Event notes, filters, card fields, grammar, and a language picker.
- The same checks in Obsidian or the terminal. Wanting those would favor a checker
  inside bob.
- **Look again if** wrong marks stay above 5 per 100 tasks after a few weeks of use.
