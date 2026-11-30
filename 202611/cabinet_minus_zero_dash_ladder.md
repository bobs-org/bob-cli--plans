---
tier: epic
title: "Cabinet keys: -0 for Properties and a two-way -- ladder that previews itself"
goal: "On every property card, a first `-` arms one cabinet pick that shows on the card
  and in the footer exactly what `--` will do; `-0` toggles Properties; bare `_` is
  Vim's again; and `--` closes an open Properties first, then fills the stack from the
  bottom and drains it from the top, one drawer per press, turning only at full or
  empty.

  "
decisions:
  underscore_hint:
    ask:
      Show a one-time "Properties moved to -0" footer hint on the first bare _ per
      session?
    default: true
    why:
      Eases a week-old habit at no cost; _ still reaches Vim and the hint is deleted
      later
    answer: true
  memory_glossary:
    ask:
      Rewrite the nine glossary strands (Cabinet, Property Card, seven cards) that spell
      out the old keys?
    memory:
      - glossary:cabinet
      - glossary:property-card
      - glossary:area-card
      - glossary:project-card
      - glossary:bank-card
      - glossary:notebook-card
      - glossary:prose-card
      - glossary:record-card
      - glossary:ref-card
    default: true
    corrects: In Live Preview Vim normal mode, `_` toggles Properties.
    answer: true
phases:
  - id: ladder-model
    title: Ladder resolver, heading memory, and two listener/keycap fixes
    depends_on: []
    size: medium
    description:
      "ladder-model: add the pure `--` resolver, the session heading memory with its
      settle overlay, and the ladder snapshot as an unwired, exhaustively tested
      fragment; fix the pick's workspace-listener leak and temporal cards' missing
      keyLive."
  - id: preview-surfaces
    title: Typed footer payload and on-card target painting
    depends_on:
      - ladder-model
    size: medium
    description:
      "preview-surfaces: replace the footer's regex round-trip with a typed cabinets
      payload, add the lead-sentence, chip-gauge, and target rendering, teach the card
      chrome to paint a `--` target and verb tag, and ship the CSS, all dormant and
      tested."
  - id: minus-switch
    title: The atomic -0 / -- grammar switch
    depends_on:
      - preview-surfaces
    size: medium
    description:
      "minus-switch: make `-` always arm, add `-0`, return `_` to Vim, drive `--`
      through the resolver with the preview promise, wire both previews, update
      tooltips, commands, unit and e2e key sequences, then run the gates and deploy."
  - id: docs-acceptance
    title: Docs rewrite and per-family live acceptance
    depends_on:
      - minus-switch
    size: medium
    description:
      "docs-acceptance: rewrite the cabinets reference and every card page that
      documents the old keys, add a live arm, preview, and `--` check for each card
      family to the real-Obsidian cabinets e2e, fix what it finds, and deploy."
  - id: memory-docs
    title: Glossary strands and generated bob-cli docs
    depends_on:
      - docs-acceptance
    size: small
    description:
      "memory-docs: rewrite the glossary strands the memory decision covers, republish
      memory, and regenerate and check bob-cli's generated glossary and mounted plugin
      pages."
proposed_by: bbugyi200.apollo.research.6x.linker.w0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-11-30 12:36:32
status: wip
---

- **PROMPT:**
  [prompts/202611/cabinet_minus_zero_dash_ladder.md](https://github.com/bobs-org/bob-cli--agents/blob/main/prompts/202611/cabinet_minus_zero_dash_ladder.md)

# Plan: Cabinet keys: `-0` for Properties and a two-way `--` ladder that previews itself

## Context

Bryan asked for four things on Obsidian property cards:

1. Move the Properties cabinet key from `_` to `-0`.
2. When Properties is open, `--` always closes it, as `-0` would.
3. Keep `--`'s collapse ladder (top cabinet first) and add an expansion ladder that
   opens the lowest collapsed cabinet first.
4. Make it very clear, on the first `-`, exactly what `--` will do.

Bryan asked me to lead the design and said he agrees with every requirement in the
consolidated research report
`research:202611/cabinet_dash_prefix_ladder/cabinet_dash_prefix_ladder.md` (published
from the `cabinet_minus_zero_and_dash_ladder` swarm). That report's adjustments A1–A6
are requirements here. Its A7 memory edits are gated by this plan's memory decision.

All code lives in the linked repo `bob-plugins`, under the `bob-ledger-tools` plugin.
Open it with `/sase_repo` and read its `AGENTS.md`. Edit `src/` fragments, run
`npm run build`, never hand-edit `main.js`, keep each hand-edited fragment at or below
1000 lines (split `240wm` into a sibling fragment if it would cross that), and run
`bob plugins sync` after every landed change. Only the `memory-docs` phase works in
bob-cli. The research verified code at bob-plugins `749e4eee`. HEAD has since moved:
`82720477` and `bee22015` touch the record and album-schema DOM files that carry
tooltips. Grep fresh; do not trust old line numbers.

Governing decisions:

- `decisions:cabinets-absorb-catalogs-at-render-time`. Open or closed state, the pick,
  the heading memory, and the preview are session-only view state. They never write
  frontmatter or the vault, never spawn bob, and never move or hide stored catalog
  bytes.
- `decisions:q-and-ctrl-bracket-mirror-esc`. Esc, `q`, and Ctrl+`[` cancel an armed pick
  through one dispatch. `q` never appears as a hint or keycap.
- `decisions:bob-cli-releases-ride-a-daily-train`. The bob-cli phase never edits
  `Cargo.toml` versions or `CHANGELOG.md`.

No new decision record is written. The decisions web excludes keymaps; they live in docs
(research A7).

## The design

### One sentence

> `-` opens the cabinet pick and shows what `--` will do. `--` moves the stack's water
> level one drawer at a time: Properties first, then fill from the bottom and drain from
> the top, turning only at full or empty.

This sentence leads `docs/cabinets.md` and every phase's acceptance checks.

### Grammar

The grammar applies on every card whose view has a mounted Properties foot (all 12
species), in Live Preview Vim normal mode, through the existing bare-key gate in
`248m-plugin-schema-double-equals.js`.

| Keys                          | Action                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `-`                           | Arms the pick on every card. It never toggles anything, and the preview appears.                              |
| `-0`                          | Toggles Properties.                                                                                           |
| `-1` … `-9`                   | Toggles that cabinet. Numbering is unchanged: bottom-up from `1` just above Properties.                       |
| `--`                          | Takes exactly one ladder step, then ends the pick.                                                            |
| `-` then Esc / `q` / Ctrl+`[` | Cancels. Nothing changes.                                                                                     |
| `-` then any other key        | Disarms and passes the key through, so `-_` is just Vim's `_`.                                                |
| bare `_`                      | Vim's first-non-blank motion again, on every note.                                                            |
| bare `0`, `=`, `+`            | Unchanged: Vim `0`, species editor, Property Editor. `=` and `+` still disarm an armed pick and pass through. |

The 350 ms minus guard (`propertyCardMinusGuardUntil`) is deleted. The `--` habit it
simulated is now the real command. Four dashes are exactly two steps, with no timing
dependence. Key repeat is swallowed while armed. An armed out-of-range digit nudges
`Choose 0–N` (or `Choose 0` on a card with no extras) and stays armed, as today.

Card shapes change as follows (research A1, A5). One-extra cards (Bank Setup, a lone
Prose or Outline) and details-fold cards (record, notebook, ref, leaf area and project)
lose their instant bare-`-` toggle and get `--` or `-1` instead. Day, week, quarter, and
year cards gain the prefix, which means they lose Vim's bare `-` and get `_` back.

### The ladder rule

**Rungs** are the numbered extras above Properties, including delegated Schema, Setup,
and Outline. A card with no extras but a compact details fold has that fold as its
single rung; the fold has no digit. Day through year cards have no rungs.

The resolver is pure. Given a snapshot and the path's heading memory, it returns one
plan by these rules:

1. **Properties open → close Properties.** This never reads or changes the heading. `--`
   never opens Properties; `-0` does that.
2. **No rungs → nothing.** Properties is closed and there is nothing to step. `--`
   consumes the key and ends the pick, and the preview has already said so.
3. **All rungs closed → open the lowest** (rung `1`, or the details fold). The heading
   becomes up.
4. **All rungs open → close the highest.** The heading becomes down.
5. **Mixed → follow the heading.** Up opens the lowest closed rung; down closes the
   highest open rung. With no heading, go up.

Worked trace on an area card whose rungs are `1` Prose, `2` Albums, `3` Notebooks, and
`4` Projects, all closed:

| Keys | Preview after the first `-` | Result            | Heading                      |
| ---- | --------------------------- | ----------------- | ---------------------------- |
| `--` | `- open Prose`              | {1}               | up                           |
| `--` | `- open Albums`             | {1,2}             | up                           |
| `-0` | —                           | Properties opens  | up (Properties never steers) |
| `--` | `- close Properties`        | Properties closes | up                           |
| `--` | `- open Notebooks`          | {1,2,3}           | up                           |
| `-2` | —                           | {1,3}             | down (you closed something)  |
| `--` | `- close Notebooks`         | {1}               | down                         |
| `--` | `- close Prose`             | {}                | down, turns at empty         |
| `--` | `- open Prose`              | {1}               | up                           |

Read literally, the request would have reopened Albums at row 7. That oscillation is why
the heading exists (research A2).

### Heading memory

The heading memory is a session-only map keyed by note path. Each entry holds the set of
rung kinds (its membership), the set of open rung kinds, the heading (`up`, `down`, or
none), and an optional unconfirmed step. It lives beside the existing cabinet session
state in `240wb`: it follows renames and is forgotten when the note is released. It is
never persisted.

- **Observe** happens on every arm. If membership changed (a cabinet appeared or went
  away), clear the heading. Otherwise compare open sets with the last observation: only
  new opens steer up, only new closes steer down, and both or neither keep the heading.
  This one comparison catches digits, header clicks, Outline reveals, and other panes
  across all three state owners without hooking any of them. Properties changes never
  steer.
- **Record** happens after every successful rung toggle, whether from a digit, `--`, or
  the Step command. Opening sets the heading up and closing sets it down. Record stores
  the expected open set and marks the step unconfirmed. A failed toggle records nothing.
- **Settle overlay.** Content cabinets flip `aria-expanded` synchronously; fold owners
  and Properties may repaint a frame later. Until the DOM agrees with an unconfirmed
  step, for at most 1000 ms, observation, planning, and the intent check all use the
  recorded expectation for that one kind. After that the DOM wins. This keeps a fast
  `----` at exactly two steps whatever each owner's repaint timing. If every owner
  proves synchronous, the overlay is inert, but its test stays.

### The preview: every keycap you see is the next key

The first `-` is the moment that teaches. The design follows one principle: **while
armed, every keycap on screen names the very next key to press, and the `--` target says
its verb in words.** The `-` keycap means "press `-` again". Digits mean "press this
digit". Chevrons stay honest: they only ever show current state.

**On the card, painted synchronously at 0 ms:**

```text
 ▸ Projects   · 4 active                     4
 ▸ Notebooks  · 2 notebooks                  3
┆▸ Albums     · 3 albums          [-] open   2┆   ← dashed accent ring: `--` opens this
 ▾ Prose      · 5 notes                      1
 ▸ Properties · 9 keys                       0
```

- Every keycap lights its digit, and Properties shows `0` instead of `_`. Armed states
  with zero or one extras are valid now.
- The target drawer front gets `data-cabinet-next="open"|"close"` and a verb tag just
  left of its keycap: a mini `-` keycap and the word **open** or **close**. An open
  target wears a dashed accent ring, like the outline of a drawer about to slide out. A
  close target wears a solid 3 px accent stripe on its leading edge. The cue uses shape
  as well as colour.
- When the details fold is the rung, the fold control gets the same attribute, ring or
  stripe, and verb tag.
- When Properties is open, Properties is the target: `[-] close  0`.
- Row height never changes. The tag sits in the trail and the summary absorbs the width
  by ellipsizing. Arming never moves focus or scrolls. Execution may minimally reveal an
  opened header (`block: "nearest"`, as today).

**In the walker footer, the overlay leads with the promise:**

```text
▤ Cabinets   [-] open Albums   0 Properties ▸ │ 1 Prose ▾ · ⟨2 Albums ▸⟩ · 3 Notebooks ▸ · 4 Projects ▸   esc
```

- The lead sentence comes first: a `-` keycap, the verb, and the noun. It never sheds or
  truncates. On a card with nothing to step it reads `[-] no other cabinets` in muted
  ink, right beside the `0 Properties` chip it points to.
- Chips run in ladder order. `0 Properties` comes first, set off by a thin divider, then
  `1…N`. Open chips are filled and closed chips are outlined, so the row doubles as a
  level gauge. The target chip carries the card's ring or stripe.
- Timing: the footer pushes at 0 ms when the armed stack is off-screen, where it is the
  only cue, and after the existing 150 ms anti-flash delay when the stack is visible.
  The resolver runs synchronously either way, so a fast `--` is never wrong.
- Shedding: `esc` goes first, then chip nouns ellipsize. The label, lead, keycaps, and
  state glyphs never clip. `q` never appears.
- The `aria-live` region (polite) announces, for example:
  `Cabinets. Minus opens Albums. 0 Properties, closed. 1 Prose, open. 2 Albums, closed. Escape cancels.`
  Focus never moves.
- Under `prefers-reduced-motion` there are no transitions, but every cue still appears.
  Under `forced-colors` the ring and stripe use `Highlight` and the words carry the
  meaning.
- At rest, hover keycaps read `-0` on Properties and `-1`…`-N` on extras, including `-1`
  on one-extra cards. The details fold's rest keycap reads `--`. There is no always-on
  `--` marker on a calm card.

The research rejected these vehicles, and so does this plan: toasts on arm, which-key
popups, rewriting header nouns, chevron-only or animated-chevron cues, ghost or
translucent drawers, and always-on markers.

This plan refines the research report in two ways, and both are deliberate. The footer
lead shows the remaining `-` keycap instead of `--`, so the whole armed surface obeys
one rule. The no-op copy is a short muted `no other cabinets` instead of a long sentence
that repeats the `0` chip beside it.

### Reliability contract

1. **One resolver.** The preview and the execution call the same pure function.
2. **The preview is a promise.** At `--`, the handler recomputes the plan from a fresh,
   validated snapshot. It acts only if the action and kind match what was shown.
   Otherwise it consumes the key, disarms, and says `Cabinets changed — press - again`.
   Nothing is ever silently retargeted.
3. **Intent, not toggle.** It never toggles a target that is already in the promised end
   state. That case is refused with the same message. A stale paint can therefore never
   reverse a drawer.
4. **`--` always ends the pick.** That holds for success, refusal, and the no-op alike.
5. **Session only.** No vault writes, no bob spawns, no frontmatter
   (`decisions:cabinets-absorb-catalogs-at-render-time`).
6. **Guards.** IME composition, modifier chords, window blur, hidden documents, mouse
   down, and leaf, layout, or file changes all disarm, as today.

### Commands

- `toggle-card-properties` is unchanged.
- `toggle-card-details` keeps its id, because e2e scripts and Command Mode reference it.
  Its display name becomes **Pick card cabinet**, because it runs the `-` dispatch and
  arms, including in Reading view.
- New: `step-card-cabinets`, **Step card cabinets**. It observes, plans, acts with the
  intent check, and records, with no preview because the palette has none. The no-op
  case shows `No other cabinets — -0 toggles Properties` as a Notice.
- Bob Command Mode's curated surface list
  (`plugins/bob-command-mode/src/160-sheet-rank.js`) shows the renamed title and the new
  command beside the existing two.

### The `_` hint

> [!decision] underscore_hint The first bare `_` per plugin session gets a hint when it
> lands in Live Preview Vim normal mode on a view with a mounted Properties foot and no
> armed pick. The walker footer shows `Properties moved to -0` for about 2.5 s. The key
> is never consumed, so the cursor still moves. One named constant gates the hint. The
> `minus-switch` worker records a `PROPOSED FOLLOW-UP:` to delete it after the
> transition.

> [!decision] underscore_hint = no Bare `_` simply goes back to Vim with no hint code at
> all.

There is no permanent `_` alias.

## Phase `ladder-model`: Ladder resolver, heading memory, and two listener/keycap fixes

Build the brain as an unwired, exhaustively tested fragment. User-visible behavior does
not change.

- Add a new fragment, `src/240wo-plugin-cabinet-ladder.js`, registered in
  `fragments.json`. It provides:
  - **Snapshot.** `propertyCardCabinetLadderSnapshot(view)` returns
    `{ path, properties: { open } | null, rungs: [{ kind, number, noun, open }], rungSource: "cabinets" | "details" | "none" }`.
    Rungs come from `propertyCardCabinetsInView(view)` in ascending number order.
    Properties state comes from the stack row when present, else from the mounted foot
    (`propertyCardCanToggleProperties` plus the foot's open state). Verify this on a day
    card, whose Properties may not sit inside a cabinet stack. When there are no extras
    but a details fold exists, the single rung is `{ kind: "details", number: null }`,
    named by the fold control's own noun text, else `details`.
  - **Plan.** `propertyCardCabinetLadderPlan(snapshot, entry)` returns
    `{ action: "open" | "close" | "none", kind, number, noun, heading, reason }` plus a
    `signature` (`action:kind`) used for the promise check. It implements the five rules
    exactly as written above.
  - **Memory.** `…LadderObserve(path, snapshot, now)`,
    `…LadderRecord(path, snapshot, kind, nowOpen, now)`,
    `…LadderEffective(path, snapshot, now)` (the settle overlay), `…LadderForget(path)`,
    a rename carry wired into `propertyCardCabinetRenamePath`, forgetting wired into
    `propertyCardCabinetReleasePath`, and a `…ResetForTests` hook.
- **Listener leak fix.** `propertyCardCabinetPickRegisterWorkspaceDisarm` registers
  three workspace listeners per arm but "removes" them through an always-empty
  `_workspaceHandlers` map. Keep the returned EventRefs and remove each one with
  `workspace.offref(ref)` (fall back to `ref.off?.()`, then `registerEvent`). Delete
  `_workspaceHandlers`.
- **keyLive fix.** `296da-plugin-intention-card-foot.js` builds foot specs without
  `keyLive`, so day through year Properties never shows a hover keycap. Pass it the way
  the home-card foot does (`249e`).

Tests: add `scripts/test-ledger-tools-cabinets-ladder.cjs` to `npm test`.

- An exhaustive sweep over N = 1…9 rungs × every arrangement × heading {none, up, down}
  × Properties {open, closed} asserts the five rules.
- Repeatedly applying plan then record from empty gives N opens ascending, then N closes
  descending, and so on. That is period 2N and never a 2-cycle.
- Observe: opens only steer up, closes only steer down, both or neither keep the
  heading, a membership change clears it, and Properties never steers.
- The details single rung alternates. A card with no rungs gives `none`, or closes
  Properties when it is open.
- The settle overlay is used within the window and yields once the DOM agrees or the
  window passes.
- Rename carries memory; release forgets it.
- An arm/disarm cycle leaves zero workspace listeners.
- A temporal foot spec carries `keyLive`.

## Phase `preview-surfaces`: Typed footer payload and on-card target painting

Build both preview surfaces as dormant, tested capabilities. The grammar is untouched.
The only visible changes: the footer appears at 0 ms when the stack is off-screen, and
stale CSS is gone.

- **Footer payload** (`122-walker-footer-host.js`):
  - `walkerFooterOverlayPush(plugin, payload, options)` accepts either a string,
    rendered as plain text as today, or a cabinets payload:
    `{ kind: "cabinets", label, lead: { key, verb, noun, muted } | null, chips: [{ key, noun, state: "open" | "closed", target: "open" | "close" | null, role: "properties" | "rung" }], cancel, text, announce }`.
  - Delete `walkerFooterCabinetOverlayParts` and its regex.
  - Render chips in payload order with `data-state` and `data-target`. The Properties
    chip gets a divider class. The overlay gets a dedicated nudge slot, so that
    `propertyCardCabinetPickNudge` stops appending to `textContent`. `text` feeds
    `aria-label` and the fallback strip; `announce` feeds the live region.
  - Fit and shed: cancel goes first, then nouns ellipsize. The lead never sheds.
- **The pick's payload today** (`240wm`): build a payload that reproduces today's
  overlay text byte for byte: chips `1…N` ascending, then `_ Properties`, no lead.
  Implement the viewport-aware delay: push at 0 ms when the armed stack does not
  intersect its view's scroller viewport, otherwise wait 150 ms. Keep the test delay
  hook.
- **Card chrome** (`240wk`, `240s`):
  - `propertyCardCabinetPaintPick(stack, armed)` accepts
    `{ numbering, propertiesKey, target: { kind, verb } | null }` and still accepts the
    legacy array. It paints `propertiesKey` on the Properties keycap. It sets
    `data-cabinet-next` on the target panel and inserts the verb tag
    (`.bob-cabinet-next` > `kbd.bob-cabinet-next-key` "-" + `.bob-cabinet-next-verb`)
    before the keycap. Disarm clears every attribute and tag.
  - Add `propertyCardFoldPaintNext(control, verb | null)` for the details fold.
  - `propertyCardCabinetPaintRestKeys` gains an option that paints `-0` on Properties
    and `-N` on every numbered extra, lone extras included. Its default output stays
    today's.
- **CSS** (`styles.css`):
  - Card: the armed keycap style; the open target's dashed accent ring and the close
    target's 3 px leading stripe on the drawer front; the verb tag (small, muted accent,
    mini keycap). Row height stays unchanged.
  - Footer: the lead sentence; filled versus outlined chips; target chip emphasis
    matching the card; the Properties divider; a muted no-op lead.
  - `prefers-reduced-motion` and `forced-colors` rules, plus the narrow-container shed
    rules.
  - Delete the dead `[data-cabinet-rest-key="-"]` armed selector. Style the Properties
    keycap from `[data-cabinet-kind="properties"]`.
- **Preview harness**: add footer states to `scripts/preview-walker-footer.cjs` and its
  template: open lead, close lead, Properties target, no-op lead, and narrow width.
  Bryan can then eyeball the look as HTML before the switch.

Tests (walker-footer, cabinets-chrome):

- A legacy-equivalent payload's `text` is identical to today's string.
- String payloads still render as plain text.
- The lead never sheds, and cancel sheds first.
- Target and state attributes render correctly.
- Paint and clear leave no stray attributes, for cabinets and for the details fold.
- The rest-key option and its default both produce the right output.
- The off-screen stack pushes at 0 ms and the visible stack after the delay.

## Phase `minus-switch`: The atomic -0 / -- grammar switch

This phase lands the grammar, the ladder, and both previews together in one deploy. The
heading must never ship without its preview (research A3), and the vault should go
through one grammar change, not several.

- **Gate** (`248m`):
  - Delete the `_` arm and the whole minus-guard block and field.
  - The `-` arm can act when the view has a mounted Properties foot or any rung. It runs
    `propertyCardCabinetRoute`, which now always arms.
  - While a pick is armed, only `-` defers to the pick. `_` is no longer special
    anywhere, so it reaches Vim after the pick disarms on it.
  - Register `step-card-cabinets` and rename the `toggle-card-details` display name.
  - Add the `_` hint when `underscore_hint` is yes.
- **Pick** (`240wm`):
  - `propertyCardCabinetRoute` and `…CanRoute` always arm when there is a Properties
    foot or a rung. Delete the 0-extra and 1-extra instant paths.
  - On arm: take the ladder snapshot, observe, plan on the effective snapshot, and paint
    the card with `{ numbering, propertiesKey: "0", target }`. Paint the details-fold
    target when that is the rung. Push the footer payload (lead, `0 Properties` first,
    gauge chips, no-op copy) and the announce text.
  - Keys:
    - `0` toggles Properties. If Properties is no longer mounted, give the changed
      message.
    - `1`–`9` work as today, plus a record on success.
    - `-` runs the promise check, then the intent check, then the step, then a record.
    - Delete the `_` branch.
  - Keep the existing post-toggle confirmation and reveal behavior.
- **Chrome**:
  - Rest keys use the `-0` / `-N` option.
  - The details fold's rest keycap reads `--` (`propertyCardFoldAddKeycap`).
- **Tooltips**: `(_)` becomes `(-0)`, and the details `(-)` becomes `(--)`. They live in
  every card DOM fragment that carries them (research lists `241x`, `242j`, `248b`,
  `249c`, `249h`, `249m`, `249r`, `240s`); grep for `(_)` and `(-)` because HEAD moved.
- **Command Mode**: update the curated titles, add the Step row, and update
  `scripts/test-command-mode-sheet.cjs`.
- **Unit tests**: rewrite `scripts/test-ledger-tools-cabinets-keys.cjs`. The old
  `Properties is outside the -- search` case is reversed on purpose. New cases cover:
  - `-` arms on 0-extra, 1-extra, details-only, and Properties-only cards;
  - armed `0`;
  - full up and down cycles for N = 1, 2, 5;
  - Properties interrupting the ladder in both directions;
  - a digit or click flipping the heading;
  - promise-mismatch refusal and intent refusal;
  - the details rung, and the no-op on a day card;
  - `-_` and bare `_` passing through;
  - four dashes being exactly two steps, including with a fold owner that repaints a
    frame late;
  - key repeat being swallowed.

  Update `…schema-double-equals` (no `_` arm or guard; the hint fires once and never
  consumes), `…cabinets-chrome`, and `…walker-footer` to the live grammar.

- **E2E key sequences**: change `_`-for-Properties to `-0`, and change the bank flow
  that used `toggle-card-details` to toggle Setup to the new grammar. This covers
  `obsidian-cabinets-e2e.cjs`, `obsidian-card-foot-e2e.cjs`,
  `obsidian-bank-ui-e2e-setup.cjs`, `obsidian-note-cards-e2e.cjs`,
  `obsidian-album-ui-e2e.cjs`, and their offline wrappers.
- **Gates**: `npm run build`, `npm test`, then the real-Obsidian cabinets e2e from
  `docs/develop/validation.md` (`xvfb-run -a node scripts/obsidian-cabinets-e2e.cjs …`).
  Also run the card-foot, note-cards, and bank-ui walkthroughs if the environment can.
  Then run `bob plugins sync`. Report any gate that could not run.

## Phase `docs-acceptance`: Docs rewrite and per-family live acceptance

- **Docs** (bob-plugins `docs/`):
  - Rewrite the `docs/cabinets.md` pick section as "The `-` pick and the `--` ladder".
    It covers: the one sentence; the grammar table; the five ladder rules; the worked
    trace; the preview, with both mock-ups; the reliability promise; and the commands.
  - Update every page that documents the old card keys: `area-and-project-cards`,
    `record-card`, `ref-card`, `intention-card`, `notebook-card`, `prose-card`,
    `albums`, `property-editor`, `bob-ledger-tools` (it still claims "`-` toggles
    Properties"), `bob-navigation-hotkeys`, `develop/architecture`, and
    `develop/validation`, which needs the new e2e coverage.
  - Run `npm run docs:check`.
- **Acceptance**: extend `obsidian-cabinets-e2e.cjs` with one live check per card
  family: area, project, album, record, notebook, prose with and without children, ref,
  bank, day, and week/quarter/year. Each check covers:
  - the first `-` paints the target attribute and verb tag, and the footer lead agrees
    with the resolver;
  - `--` changes exactly the previewed drawer;
  - `----` takes two steps;
  - with Properties open, `--` closes Properties first;
  - `-0` toggles Properties;
  - bare `_` moves the cursor and changes no cabinet;
  - no vault writes and no bob spawns.

  Capture armed-state screenshots for review. Fix any defect found and re-run the unit
  gates.

- Run `bob plugins sync`.

## Phase `memory-docs`: Glossary strands and generated bob-cli docs

This phase works in bob-cli.

> [!decision] memory_glossary Use `/sase_memory_write` to rewrite the key paragraphs of
> `glossary:cabinet` and `glossary:property-card` to the shipped grammar: `-` arms,
> `-0`, `-1…-9`, the `--` ladder rule in one or two sentences, and the preview. Then
> rewrite the key sentences in `area-card`, `project-card`, `bank-card`,
> `notebook-card`, `prose-card`, `record-card`, and `ref-card` the same way. Replace
> text; do not append. Keep each strand about its current length.

After any accepted strand edits:

- Run `sase memory init`.
- Run `just docs-gen` to regenerate `docs/reference/glossary.md` and refresh the mounted
  plugin pages from the updated bob-plugins docs, then run `just docs-check`.
- Do not edit `Cargo.toml` versions or `CHANGELOG.md`.

If the memory decision was declined without human review, record a `PROPOSED FOLLOW-UP:`
note on the phase bead instead of editing that strand. Still regenerate and check the
mounted docs.

## Out of scope and reopen conditions

- If the remembered heading ever feels wrong in practice, the agreed retreat is the
  research's stateless split: `--` collapses only, and a second chord expands. Timers,
  inactivity resets, and viewport guessing stay rejected.
- A stay-armed "hydra" (repeated bare `-` after one arm) stays a possible later
  extension, not part of this plan.
- Removing the `_` hint is a follow-up the `minus-switch` worker proposes.
