---
tier: tale
title: Repair Copy card naming and finish bob-cli-vt
goal:
  Honor the naming API and Copy card contracts, restore docs gates, and close
  bob-cli-vt.
size: medium
proposed_by: bbugyi200.athena.bob-cli-vt.land
proposed_with: codex/gpt-6-astra
bead: bob-cli-vt
status: done
---

- **PARENT:**
  [202612/copy_card_bullet_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md)
- **BEAD:**
  [bob-cli-vt](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vt/README.md)
- **AGENTS:**
  - [bbugyi200.athena.bob-cli-vt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vt.land.md)
- **COMMITS:**
  - [2a28b6a](https://github.com/bobs-org/bob-plugins/commit/2a28b6a301ba01639339f426c17d95d0d12cb019)
    — fix(copy-card): repair naming guards, settlement, and single notice

# Repair the Copy card naming contract and finish bob-cli-vt

## Scope and landing ownership

Finish the remaining work of epic `bob-cli-vt`, whose approved plan is
`plan:202612/copy_card_bullet_link.md`. Its phases `bob-cli-vt.1`, `.2`, and `.3` are
closed. This tale's coder owns the repairs **and the epic's final closeout**; there is
no later land-agent resume. Do not wait for this work's own commit, SHA, push, or CI
before closing: verified final code and epic closure belong in the same turn. Do not
create a child epic for this bounded work.

Work lives in linked `bob-plugins`. Open it with `/sase_repo` and read its `AGENTS.md`.
Edit source fragments, rebuild generated `main.js`, keep hand-edited fragments at most
1000 lines, and deploy with `bob plugins sync`. Resolve the original plan through
`sase artifact read`; its repository-relative path is `202612/copy_card_bullet_link.md`
in the plans sidecar. Do not edit that plan's implementation scope; set its status to
done only after closing the epic.

The epic has no `parent_bead` as of this audit. Recheck before final closeout in case
the link changes. All original decisions remain in force:

- `decisions:task-block-anatomy`: naming is restricted to conservative note-bullet
  targets; managed lines, logs and their children, wires, drawer headers, and
  requirements must remain excluded. Existing ID'd list rows remain read-only link
  targets.
- `decisions:q-and-ctrl-bracket-mirror-esc`: preserve Esc/q/Ctrl+[ dismissal and the
  text-input exception for q.
- `decisions:notebook-routes-write-notes`: notebook bullets are first-class naming and
  linking targets.

## Verified baseline and integration findings

The lander read every phase and note and reviewed implementation commits `874b5692`
(naming API), `45e1ac8c` (bullet row), `7cb8d5b3` (empty title fix), and `632c54e9`
(name-and-copy), plus current source. The B reservation, existing key meanings,
canonical disambiguation, TASK/BULLET/CHIP order, duplicate protection, and conservative
no-ID predicate are implemented. The four focused suites listed below passed all 124
tests. The phase agents reported full npm tests, real Obsidian acceptance, screenshot
inspection, and deployment, but the gaps below were not covered.

The integration audit reached `bob-plugins b8ead910` and `bob-cli aab29d2a`, both
matching fetched `origin/master`. Intervening plugin commits `cac0be20` and `b8ead910`,
plus CLI docs commit `aab29d2a`, add Depends-On/Blocks mint-confirm. That flow collects
IDs before its atomic multi-note write and keeps batch reservations and undo behavior.
Do **not** replace it with `nameLine`, which writes immediately. There is no other
integration change required at this baseline; review later commits before closing.

The one `PROPOSED FOLLOW-UP:` (bob-cli-vt.3 note 1) is already triaged on `bob-cli-vt`:
declined as a standalone task because both overages came from this epic. No unrelated
follow-up remains to file. Include this outcome in the close note rather than creating a
duplicate task.

## 1. Finish the naming API's refusal and settlement guarantees

Relevant files in bob-plugins:

- `plugins/block-id-prompt/src/133-plugin-block-id-naming-api.js`
- `plugins/block-id-prompt/src/090-prompt-modals.js`
- `scripts/test-block-id-prompt-naming-api.cjs`

`buildBlockIdNamingSource` delegates fence detection to `lineIsInsideCodeFence`, which
misses the fence forms already excluded by the Copy card. Using
`scripts/block-id-prompt-harness.cjs`, each of these currently returns a source rather
than a refusal:

````js
const cases = [
  ["- ```", "  - hidden", "  ```"],
  ["    ```", "    - hidden", "    ```"],
];
for (const lines of cases) {
  const result = helpers.buildBlockIdNamingSource(
    createEditor(lines.join("\n")),
    { path: "Note.md", extension: "md" },
    1,
    lines[1],
  );
  // Current: result.source exists. Required: result.refused, no prompt/write.
}
````

Make the new API's fence exclusion agree with Copy card semantics, including list-nested
backtick/tilde fences, four-space fences, valid closers, and frontmatter. Use a
local/shared pure guard with matching vectors; avoid a runtime cross-plugin dependency.
Preserve the existing Ctrl+6/marker/(( and Pomodoro behavior outside this new API. Add
tests that call the public API and prove it opens no prompt and writes nothing for
refused inputs, while ordinary nested note bullets still work.

`BlockIdPromptModal.onClose()` skips settlement while `submitting`. If the in-flight
`submitBlockId` subsequently returns false or rejects, `submit()` only clears
`submitting`; the API promise never settles. Reproduce with a controlled pending promise
returned by a stub `submitBlockId`, call `modal.submit()`, then `modal.onClose()`, and
resolve false or reject. Current settlement callback count is zero even though the modal
is closed and `promptOpen` is false. The existing failed-submit test closes only _after_
awaiting submit and misses this ordering.

Ensure the API resolves exactly once on every terminal close/save ordering: accepted
writes resolve named with the saved ID; a closed prompt with no accepted write resolves
cancelled. A failed save while still open may stay open for correction. Catch API-owned
submit exceptions without an unhandled rejection or an unresolved closed prompt. Keep
legacy no-callback behavior and prompt ownership intact. Cover close-during-save
success, false, rejection, duplicate submit/close, ordinary cancel, and promptOpen
cleanup through the public API plus real modal methods, rather than invoking onSettled
directly.

## 2. Make name-and-copy own its single success notice and complete outcome coverage

`submitDirectBlockAdd` in `plugins/block-id-prompt/src/110-plugin-block-id-submit.js`
always emits `Added block ID`. The new API goes through that function, and
`plugins/bob-navigation-hotkeys/src/641-plugin-copy-card.js` then emits
`Named ^id · copied [[note#^id]]`. The original plan requires one success notice. The
API harness reproduces `{ state: "named", id: "bullet-id" }` with
`noticeMessages === ["Added block ID"]` before the caller's notice.

Give API-owned naming a narrowly scoped way to suppress the generic add success notice.
Keep standalone Ctrl+6, marker, (( and other existing flows' notices unchanged; do not
globally mute Notice or remove useful validation failures. After a successful copy, show
exactly one combined named/copied notice. If the ID lands but clipboard writing fails,
keep that distinction in one outcome notice and leave the saved name in place.

Extend `scripts/test-navigation-copy-card-view.cjs` (and the model suite only where
needed) to verify the original plan's missing cases: cancellation is silent with
unchanged clipboard; refusal reports its reason; rejected clipboard writes report
named-but-not-copied; absent/old API version leaves the row dimmed; stale
`copyCardOpenToken` prevents an old flow from copying or notifying after a newer open.
Exercise actual Block ID submission in at least one integration test so a fake API
cannot conceal duplicate notices. Preserve the existing close-before-prompt behavior and
canonical link rule.

## 3. Restore documentation budgets without changing contracts

Both pages were within their caps immediately before this epic. Using
`bob_docs.markdown.count_words` from bob-cli's `tools/docs` on `git show` content gives:

| bob-plugins revision                | plugin-apis.md (cap 8000) | bob-navigation-hotkeys.md (cap 6000) |
| ----------------------------------- | ------------------------: | -----------------------------------: |
| `8075e738` (pre-epic)               |                      7999 |                                 6000 |
| `874b5692` (API)                    |                      8166 |                                 6000 |
| `45e1ac8c` / `7cb8d5b3` (row)       |                      8166 |                                 5999 |
| `632c54e9` (name-and-copy)          |                      8166 |                                 6026 |
| `b8ead910` (subsequent integration) |                      8166 |                                 6026 |

`npm run docs:check` currently reports the API overage as a warning and the navigation
reference overage as its hard lint failure. Contrary to the phase 3 proposal, these are
epic-caused. Read the docs reference memory before editing. Condense redundant prose in
`docs/develop/plugin-apis.md` and `docs/bob-navigation-hotkeys.md` to fit both caps
while retaining the new contract and useful examples in `docs/copy-card.md` /
`docs/block-id-prompt.md`. Preserve existing published paths, links, and generated
inventory blocks. Do not raise caps, add exemptions, or move documentation architecture
for this small repair. Regenerate inventory only through its normal command if needed.

## 4. Verify, deploy, and complete the epic in this same work stream

Re-read `bob-cli-vt`, all descendants and notes, and the linked plan; account for any
new notes or commits since the baseline above. The remaining scope is the repairs above,
not reimplementation of finished phases.

Run the appropriate gates on the repaired tree:

- In bob-plugins, `npm ci` after checkout/lockfile changes, `npm run build`, and
  `npm test` (includes generated build and inventory checks).
- Focused debugging command, if needed:
  `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-block-id-prompt-naming-api.cjs scripts/test-navigation-copy-card-model.cjs scripts/test-navigation-copy-card-view.cjs scripts/test-navigation-copy-card-task-scope-performance.cjs`.
- In bob-plugins, run `npm run docs:check` with `BOB_CLI_DIR` explicitly set to your
  current bob-cli workspace root. This keeps the gate on the audited host checkout
  instead of the script's external cache fallback. Both page caps must be satisfied.
- Extend/run
  `xvfb-run -a node scripts/obsidian-copy-card-e2e.cjs --out <temporary-output-directory>`.
  The existing harness clicks Save for naming; drive actual Enter for the promised
  B/Enter flow as well. Verify only the chosen bullet changes, children remain
  unchanged, cancellation preserves bytes/clipboard, and a successful flow adds exactly
  one notice. Inspect the actionable BULLET screenshots and retain the existing
  light/dark checks.
- Run `just check` in bob-cli as the file-change verification gate. Never run
  `just check-full`; a check-full failure after check passes is infrastructure work, not
  remaining epic scope.
- Run `bob plugins sync` from the opened plugin checkout. Follow its AGENTS.md
  deployment reconciliation procedure on a refusal, never use `-F` casually. Do not make
  closeout depend on your own future commit, push, or CI. If a command needs a SASE
  monitor, its successor must finish this same closeout once the result arrives; do not
  leave the landing for an absent land agent.

The final step is the following concrete closeout (after repairs and required
verification, before final commit declaration):

1. Run `sase bead epic-symbols bob-cli-vt`. The lander found no entries, but recheck.
   Resolve every remaining entry by wiring, privatizing, a legitimate non-test pragma,
   or deletion per Symvision policy; re-key only to a still-open later bead that
   actually needs the exemption. Do not leave a stale whitelist.
2. Recheck descendant and linked-plan readiness. Then run
   `sase bead close bob-cli-vt --note "<verified repaired naming guards and settlement, one-notice behavior, original scope/decisions, integration review, gate results, and the declined bob-cli-vt.3 docs proposal retained and fixed within the epic>"`.
   Do not force to make it succeed. On leftover symbols, clean them and retry; on
   unfinished phases, finish or reopen them. Only deliberately canceled or superseded
   work can use force with an explicit reason and that resolution; never force a
   successful nested landing.
3. Run `just symvision` if available in the relevant repo(s). If no recipe exists,
   record that explicitly; the absence is not a reason to invent one.
4. Open the plans sidecar with `/sase_repo`, audited-read
   `plan:202612/copy_card_bullet_link.md`, and set `status: done` in its frontmatter at
   `202612/copy_card_bullet_link.md`. Preserve other metadata.
5. Run `sase bead read bob-cli-vt -r "Need the parent link"`. There was no parent at the
   audit, so normally finish here. If one was added, handle it by type: a phase parent
   closes normally only after verifying this child fulfilled that phase, leaving its
   containing epic to its waiting lander. For a plan parent, review its prior landing
   note, every descendant/note and linked plan, and post-child drift; rerun readiness
   checks, retire its epic symbols, close normally, run available symvision, mark its
   plan done, and repeat through fully complete directly parented plan ancestors. At the
   first incomplete or ambiguous parent, record the blocker there and report it. Never
   force a successful ancestor close.
6. Finish through `/sase_final`, declaring every edited repository, including plugins
   and the plans sidecar. Include the follow-up triage and verification in the final
   result.
