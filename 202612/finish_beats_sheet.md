---
tier: tale
title: Finish the Beats sheet and the Record Card's beat chips, then close Prose Albums
goal:
  Every Beats sheet key does what the approved Prose Albums design says, fast key
  presses never lose a gesture or get refused, each beat's record shows its folds or
  host in the note, and epic bob-cli-xs is closed.
size: medium
proposed_by: bbugyi200.athena.bob-cli-xs.land
proposed_with: claude/opus
bead: bob-cli-xs
status: done
---

- **PARENT:**
  [202612/prose_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)
- **BEAD:**
  [bob-cli-xs](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xs/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md)
- **COMMITS:**
  - [0e7a99d](https://github.com/bobs-org/bob-plugins/commit/0e7a99dfb98fc9856f6bae7de0f532e90ba2c06d)
    — feat(beats): finish the Beats sheet and show beat chips on the Record Card

# Plan: Finish the Beats sheet and close Prose Albums

## Why this exists

Epic `bob-cli-xs` (`plan:202612/prose_albums.md`) is done on the bob-cli side: the
binding, the beat plan, typed writes, story order, `bob prose cues`, the migration, and
the memory notes all check out, and `just check` passes. The landing review found that
the plugin side misses parts of the approved design. This tale finishes those parts and
closes the epic.

The gaps, each confirmed in the source, the first three also by running the code:

| Gap                                                               | What Bryan would see                                                                                |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `q` in the cue box closes it and drops the text                   | Typing "quality" in a cue loses the cue                                                             |
| `J` moves a beat up and `K` down                                  | The reverse of `j`/`k` and of every other card editor                                               |
| Quick repeats are lost or refused                                 | A second `J` during a write is dropped; place, undo, place can say "changed on disk"                |
| `h` on an anchor moves its folds away instead of making it a fold | On an anchor with no folds, picking a host does nothing                                             |
| Nothing asks for a cue after a seed is triaged                    | One more key, every time                                                                            |
| Cutting an anchor never offers "cut its folds too"                | Dropping a whole beat takes one dialog row per fold, or isn't possible                              |
| A section with no anchor can't take a fold                        | The one live seed, _Teach to Learn Quote_ in the Intro, can't become a fold, though `bob` allows it |
| Enter doesn't open the post from a record or the album            | The sheet just closes                                                                               |
| Carries and host chips show only inside the `=` editor            | The record in the note doesn't say what it carries                                                  |
| Two text controls lack a `bob-text` role                          | `scripts/test-prose-field-roles.cjs` fails for every bob-plugins change                             |

## Where the work is

All code changes are in the linked repo `bob-plugins`. Open it with `/sase_repo`, read
its `AGENTS.md`, and run `npm ci` first. Edit `plugins/bob-ledger-tools/src/` fragments
(at most 1000 lines each, registered in `fragments.json`), never `main.js`. bob-cli
needs no code change.

The sibling epic `bob-cli-xt` (Prose Snapshots) also edits `bob-ledger-tools`. Start
from current `origin/master`, and bump the manifest past whatever version is there.

| Part                                     | Files                                                                                                                            |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Sheet model, DOM, queue, modal, entry    | `242sd`, `242se`, `242sf`, `242sg`, `242sh`                                                                                      |
| Beat plan decode, shared rows, cabinet   | `241tl`, `241tm`, `241tn`                                                                                                        |
| Album report and its generations         | `241m-plugin-album-data-service.js`                                                                                              |
| Record Card editor beats, stranded folds | `242sb`, `242sc`                                                                                                                 |
| Record Card in the note                  | `242i` (at its 1000-line limit), `242ia`, `242j`, `242k`                                                                         |
| Tests                                    | `scripts/beats-harness.cjs`, `test-ledger-tools-beats-sheet.cjs`, `-cabinets-beats`, `-stranded-folds`, `obsidian-beats-e2e.cjs` |

## Design

### 1. Use the plan bob returns, and queue every gesture

`bob` returns the fresh plan as top-level `prose` on every successful
`bob records update` and `reorder` of a bound album. It equals the next `albums[].prose`
exactly, fingerprints included. Today the plugin ignores it and waits for the next album
report. That wait causes both the refusals and the dropped `J`/`K`.

- **Adopt it.** After a write succeeds, put the returned `prose` into the cached album
  report and notify subscribers, so the sheet, cabinet, pill, and Record Cards all move
  at once. Do it in the album data service, keyed to the write's generation: a report
  from a list that started before the write must not bring the old plan back, and the
  first newer report replaces it. A missing or malformed `prose` changes nothing, and
  the existing refresh still runs.
- **Resolve gestures when they run.** A queued gesture is a small description (beat,
  key, destination). Its envelope, fingerprints, and neighbours come from the current
  plan when its turn comes. This replaces the chained fingerprints in the overlay.
- **Show the result at once.** The overlay holds what each pending gesture will show,
  for order, host, section, and role as well as status. An entry stays until its own
  gesture settles. Today a report that carries gesture 1 clears the entry for gesture 2,
  which is the root cause of the refusal.
- **Nothing is dropped.** Remove the "Finish the current beat update before arranging"
  guard. `JJJ` moves a beat three places. If a gesture no longer applies when its turn
  comes, skip it and say so in the notice line.
- **Undo** stays one level and covers the last gesture that ran, whatever kind it was.
- **`order.move` sends only the moved beat's fingerprint.** bob renumbers siblings
  itself. Move only among siblings that are in the draft, so a parked beat is never a
  neighbour.

### 2. Make each key do what the design says

- **`J` moves down, `K` moves up.** Rename the Arrange buttons to `J Down` and `K Up`;
  `K Later` also clashes with `l Later`.
- **`h` picks a host.** A fold is re-hosted, a seed becomes a fold, and an anchor
  becomes a fold under the chosen anchor and brings its folds with it, in one envelope.
- **A section with no other anchor offers "No host".** bob accepts a fold without a host
  only there. Offer it for `h`, and for `m` when the destination has no anchor (clearing
  the old host in the same write). Do the same in the Record Card editor when the role
  changes to Fold.
- **After `a` or `h` turns a seed into a beat, the cue box opens.** Enter saves; Enter
  on an empty box, or Esc, skips it. The triage itself is already queued.
- **Confirm only when more than one record changes.** The picker already names the
  destination, and `u` undoes a single change. Confirms keep listing the folds that come
  along.
- **`q` types in the cue box.** Use the shared `bobCardTypesText` check instead of
  testing for the filter box only. Esc and Ctrl+`[` still back out.
- **Enter in the filter** returns to the rows with the filter still on, so `p` acts on a
  match. Esc clears the filter first, then closes.
- **Enter on a beat opens the post when needed.** From a record or the album note, open
  or reveal the post, then jump. A parked beat jumps to its own section when it has one.
- **The focused beat stays in view** when it changes section, including a seed leaving
  Parked: open its new section.
- **The caret's section reads "you're here"**, as in the approved mock-up.

### 3. Stranded folds: offer "the same for them"

The design gives three choices: do the same to them, pick a new host, or cancel. Only
the last two exist.

- Add one button that applies the anchor's own change to every fold, named for what it
  does: _Cut these 3 too_, _Keep these 3 for later too_, _Move these 3 to Memory too_,
  or _Put these 3 under "X" too_.
- Offer the same choice per fold, for mixed answers. Keep _Make it an anchor_.
- Nothing is chosen in advance, and **Apply together** stays disabled until every fold
  has an answer. Today it looks ready and does nothing.
- The sheet stays one component, shared by the Record Card editor, the cabinet, and the
  Beats sheet.

### 4. Carries and host on the Record Card in the note

- An anchor's card gets a `Carries` line with one chip per fold, in story order. A
  fold's card gets one chip, `in ⚓ SASE Is a Meta-Harness`. A chip opens that record.
- Build it in a new fragment from the cached report's plan, reusing
  `recordCardBeatContextModel`. Painting never spawns bob.
- Include the beat context in the card's signature, as scalars only, so the card
  repaints when the plan changes and at no other time.
- When the chip shows, don't repeat `host` as a field row.
- A record of an unbound album builds exactly the DOM it builds today.

### 5. Text roles and docs

- Mark the host filter in `242sb` and the cue box in `242se` with
  `// bob-text: literal …`. If the label box in `241ts-plugin-snapshot-sheet.js` is
  still unmarked on `origin/master`, mark it too: the lint stops at the first gap.
- `docs/beats-sheet.md`: update the key table and the Arrange, confirm, and
  stranded-folds text.
- `docs/record-card.md`: describe the chips on the card. The "Prose beat fields" section
  was inserted in the middle of another one, so the `subscriptions/*.md` paragraph now
  sits under it by mistake; put that paragraph back where it belongs.
- Update the sheet's own `?` key list.

## Rules that still hold

- bob writes nothing into the bound post
  (`decisions:prose-albums-bind-one-authored-note`).
- Role, host, cue, and order live on the record, and bob owns the order
  (`decisions:placement-facts-live-on-the-record`). The overlay is a preview of a queued
  gesture, never a second source of order.
- Reorders stay among siblings, and structure changes name their destination
  (`decisions:album-editor-reorders-stay-among-siblings-structure-changes-are-explicit`).
- `q`, Esc, and Ctrl+`[` back out one layer, and `q` types in text boxes
  (`decisions:q-and-ctrl-bracket-mirror-esc`).
- New keys in authored data ship with their editor
  (`decisions:card-editors-cover-authored-type-fields`); this tale adds none.
- No memory note changes.

## Tests

Extend the Beats harness so its fake bob checks fingerprints, refuses stale ones, and
returns the new plan. Cover:

1. Place, undo, place, with a report arriving during the second write: no refusal, and
   the row never flickers back.
2. A list that started before a write finishes after it: the new plan stays.
3. `JJJ` sends three moves and lands three places down; `K` goes up; a parked sibling is
   never a neighbour.
4. `q`, `p`, and `J` typed in the cue box stay text.
5. `h` on an anchor with and without folds, on a fold, and on a seed; "No host" offered
   only where no other anchor exists, for `h` and for `m`.
6. The cue box opens after triage, saves, and skips.
7. Single-record gestures write without a confirm; an anchor with folds confirms and
   names them.
8. Each "the same for them" envelope: later, cut, section, and host. Apply is disabled
   until every fold has an answer. Cancel writes nothing.
9. Enter from a record and from the album opens the post at the section.
10. Record Card chips for an anchor, a fold, and a hostless fold; an unbound record's
    DOM is unchanged.
11. An old bob that returns no `prose` still works through the refresh.

Extend `scripts/obsidian-beats-e2e.cjs` with a chained reorder, an anchor made a fold, a
seed triaged with a cue that contains `q`, and a whole beat cut with its folds and then
undone. It must still assert that the post's bytes never change. Review the light and
dark screenshots, including a Record Card with its chips, and fix anything that reads as
noisy.

## Checks and deploy

1. `npm run build`, `npm test`, `npm run docs:check`, and the e2e script. `npm test` had
   four failures on `e0fd2b8e` that belong to `bob-cli-xt` and are recorded there: two
   in `test-ledger-tools-ref-reparent.cjs`, one in
   `test-navigation-notebook-gestures.cjs` (`parentRuleKindOf`), and the `bob-articles`
   and `bob-project-tasks` ceilings in `test-plugin-bundle-budgets.cjs`. Any other
   failure is yours, including `test-prose-field-roles.cjs`.
2. `bob plugins sync` on this host. If it refuses, follow the repo's `AGENTS.md`: never
   pass `-F`, and wait with `/sase_monitor` if a running agent holds an unlanded build.
3. In Obsidian on the live vault, open the sheet on the real post. Move one beat and
   undo it, and confirm that the record and the post are byte-identical afterwards.

## Close the epic

This is the last step, in the same turn as the final code. It doesn't wait for this
work's own commit, push, or CI.

1. Run `sase bead epic-symbols bob-cli-xs`. It listed nothing on 2026-12-14. If it lists
   an entry now, resolve the symbol or re-key it to a bead that is still open.
2. Read the epic's landing note with
   `sase bead read bob-cli-xs -r "Close out the epic"`. Follow-up triage is finished and
   recorded there, so file nothing twice.
3. Close it:
   `sase bead close bob-cli-xs --note "<what you verified: each gap above fixed, the test and e2e results, the live check, and the accepted 44 KB prose JSON>"`.
   Never use `--force`.
4. Run `just symvision` if the justfile has it. It didn't on 2026-12-14.
5. Open the plans sidecar with `/sase_repo` (`sase repo open plans`), and set
   `status: done` in the frontmatter of `202612/prose_albums.md`.
6. The epic has no parent bead, so nothing else closes.
7. Tell Bryan that the Mac and apollo get this build the next time `bob plugins sync`
   runs there after the push.

## Not in this tale

- The separate tasks from the triage: `bob-cli-xz`, `bob-cli-y0`, `bob-cli-y1`,
  `bob-cli-y2`, and `bob-cli-y3`.
- Dragging in the sheet, cue strips under headings, and the epic's other listed
  follow-ups.
- Trimming the list JSON. Its 4 KB overage is accepted.
