---
tier: tale
title: Open the Track Card Outline by default up to ten records
goal:
  A Track Card's Outline cabinet starts expanded on first paint unless the track lists
  more than ten records, through Bob's chezmoi-managed cabinets config, with the
  boundary pinned by a bob-plugins unit test and documented.
size: small
proposed_by: bbugyi200.athena.1lw.f0
proposed_with: claude/opus
create_time: 2026-12-10 08:23:29
status: wip
---

# Open the Track Card Outline by default up to ten records

## Goal

On a Track Card, the **Outline** cabinet should start expanded on its first paint in a
session, unless the track lists more than ten records. At eleven or more it stays
closed. A manual toggle still wins for the rest of the session, as it does today.

No plugin code changes are needed. bob-ledger-tools already reads a per-card-type,
per-cabinet `{ open_up_to: N }` rule from Bob's `config.yml`, and Track Cards already
obey an explicit `cabinets.track.outline` rule. The work is:

1. add that rule to Bryan's chezmoi-managed Bob config,
2. pin the 10/11 boundary with a unit test in bob-plugins, and
3. update the two bob-plugins doc passages that still say the track Outline starts
   closed or that list only the Tracks threshold.

Use `/sase_repo` to open `chezmoi` and `bob-plugins`, and read each repo's `AGENTS.md`
before editing. All paths below are relative to the named repository. bob-cli is not
changed.

## Verified starting point

- **Config loader.** `plugins/bob-ledger-tools/src/240wn-plugin-cabinet-defaults.js` in
  bob-plugins parses the `cabinets:` block. `propertyCardCabinetConfiguredRule` lets a
  Track Card's `outline` and `tracks` cabinets match only a direct
  `cabinets.track.<kind>` rule; broad `all:` rules never open them. A
  `{ open_up_to: N }` rule opens when the count is between 1 and N inclusive.
- **Latching.** `propertyCardCabinetLatchedDefaultOpen` in
  `240wb-plugin-cabinet-state.js` latches the threshold result per path for the session,
  keyed to the config fingerprint. A config edit therefore re-resolves untouched
  cabinets on their next paint. No Obsidian restart is needed.
- **Count source.** The stack calls
  `propertyCardCabinetIsOpen(path, kind, { problems, species, count: applied.count })`
  (`240wl-plugin-cabinet-stack.js`). For the track Outline, `applied.count` comes from
  `241te-plugin-cabinet-track-records.js`: the report member count, falling back to the
  outline's record rows. That is the `N` in the closed header (`N zettels`, or
  `N zettels · M subtracks`) and in the page's stored `> [!track] N <noun>` callout.
  Subtrack section rows are not counted.
- **Current config.** Bob's config lives in chezmoi at `home/dot_config/bob/config.yml`.
  Its `cabinets.track` mapping currently holds only `tracks: { open_up_to: 29 }`. The
  comment above the block still says Track Cards ignore `all:` rules for "Records and
  Tracks"; "Records" is the cabinet's pre-rename name, now Outline.
- **Apply hook.** chezmoi's `sase/sase.yml` declares the after-commit hook
  `chezmoi update -a --force`. The host's commit of the chezmoi change therefore applies
  it to `~/.config/bob/config.yml`.
- **Existing tests.** `scripts/test-ledger-tools-cabinet-defaults.cjs` covers:
  - a fixed `track.outline` rule, and the legacy `records: open` rule;
  - broad rules being ignored on Track Cards;
  - the Tracks cabinet's 29/30 boundary.

  It has no Outline threshold case.

- **E2E isolation.** The Obsidian e2e suites write their own scratch Bob config through
  an isolated `XDG_CONFIG_HOME` or a fixture file, so the personal config cannot change
  their "starts closed" assertions. That includes the track acceptance `--` / `-1` probe
  added by `plan:202612/fix_track_outline_cabinet_keys.md`.
- **Vault snapshot (2026-12-10).** There are 61 track pages. 42 hold 1–10 records and
  will open on first paint; 19 hold 11 or more and stay closed.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time`: the Outline stays a render-time
  cabinet. Open or closed is session-only view state from config, never a vault write or
  a bob spawn. The stored `[!track]` callout and record sections stay byte-for-byte.
- `decisions:album-tracks-are-stored-projections`: track pages have one writer,
  `bob albums sync`. This change touches no track page.

## Design choice: what "more than ten" counts

The threshold compares the Outline's **header count**, which is the track's records. It
does not compare every listed row (records plus subtrack section headings). Reasons:

- It is the exact number the closed header shows (`11 zettels`) and the stored
  `[!track]` callout repeats. When the cabinet stays closed, the header itself explains
  why.
- It reuses the documented `open_up_to` contract unchanged, as `track.tracks` (29) and
  `record.links` (10) already do. No plugin code change is needed.

The trade-off: a chapter track with subtracks can list a few more rows than its record
count. For example, `9 zettels · 3 subtracks` opens and shows twelve rows. That stays
within the spirit of the "e.g. >10" request.

## Changes

### 1. chezmoi: add the rule

In `home/dot_config/bob/config.yml`, change the `cabinets.track` mapping to:

```yaml
track:
  outline: { open_up_to: 10 } # counts the track's records (the Outline header count); 11+ stay closed
  tracks: { open_up_to: 29 } # Track Cards: open unless the field lists 30+ tracks
```

In the comment block above `cabinets:`, change "Track Cards ignore `all:` rules for
Records and Tracks" to "Track Cards ignore `all:` rules for Outline and Tracks". Leave
every other line of the file unchanged. Use the canonical `outline` key, not the legacy
`records` spelling.

### 2. bob-plugins: pin the boundary

In `scripts/test-ledger-tools-cabinet-defaults.cjs`, add a test right after
`Track Card Tracks opens at a 29-track field count and stays closed at 30`. Name it
`Track Card Outline opens at ten records and stays closed at eleven`, and follow that
neighbour's style. Inject
`{ cabinets: { track: { outline: { open_up_to: 10 }, tracks: { open_up_to: 29 } } } }`
with its own `configPath`, call `H.resetPropertyCardCabinetDefaultsCache()` first, and
assert:

- `propertyCardCabinetConfiguredRule("track", "outline", …)` deep-equals
  `{ type: "upTo", max: 10 }`;
- `propertyCardCabinetConfiguredOpen("track", "outline", …)` returns `true` at count 1
  and count 10, and `false` at counts 11 and 0;
- `propertyCardCabinetIsOpen` with `species: "track"` returns `true` for a 10-record
  path and `false` for an 11-record path (use distinct paths, because latches are per
  path);
- the Tracks rule beside it still resolves independently: `true` at 29, `false` at 30.

Do not change plugin `src/` fragments or any generated `main.js`, and do not bump a
manifest version. This is a test-and-docs change only.

### 3. bob-plugins: docs

- In `docs/track-card.md`, the Outline cabinet paragraph currently ends "…The cabinet
  appears only when the track has at least one record and starts closed." Rewrite it to
  say that without an explicit `cabinets.track.outline` rule the cabinet starts closed.
  Then say that Bryan's config sets `cabinets.track.outline: { open_up_to: 10 }`, so the
  cabinet opens on first paint unless the track holds 11 or more records, counted as in
  the header. Keep the following sentences (row clicks, no Sync badge, `✎ edited`)
  unchanged.
- In `docs/cabinets.md` ("Configuring defaults"), change "Bryan's config opens the
  Tracks cabinet up to 29." to name both rules: Tracks up to 29 tracks and the Outline
  up to 10 records.
- The `open_up_to` count table already says the track Outline compares "the report
  member count, falling back to its outline record rows". Leave it unchanged.

### Out of scope

- No change to the plugins' built-in default. Absent a config rule, the track Outline
  and Tracks still start closed, and broad rules still never open them.
- No changes to bob-cli, track pages, `~/bob/bob.md`, or SASE memory. The
  `glossary:cabinet` entry already says a cabinet starts closed unless Bob's `cabinets:`
  config opens it outright or within `open_up_to`, and that stays true.

## Verification

Run every check. Report any failure with its output; do not work around it.

1. **chezmoi parse.** Run `yq '.' home/dot_config/bob/config.yml >/dev/null`. Then run
   `yq -o=json '.cabinets' home/dot_config/bob/config.yml` and confirm that the only
   difference from `HEAD` is `track.outline: {"open_up_to": 10}`.
2. **Loader against the real file.** Write a throwaway Node script in a scratch
   directory outside both repos, and do not commit it. Stub `obsidian` and
   `@codemirror/*` exactly as the top of
   `scripts/test-ledger-tools-cabinet-defaults.cjs` does. Require bob-plugins'
   `plugins/bob-ledger-tools/main.js` and take `helpers` from it. Call
   `loadPropertyCardCabinetDefaults` with these options:
   - `configPath`: the chezmoi `home/dot_config/bob/config.yml`;
   - `fsModule`: Node's real `fs`;
   - `parseYaml`: pipe the text through `yq -o=json '.' -` with `execFileSync` and parse
     the output with `JSON.parse`;
   - `Platform`: `{ isDesktopApp: true }`.

   Assert that `invalid` is `false`, `warnings` is empty, `rules.track.outline` is
   `{ type: "upTo", max: 10 }`, and `rules.track.tracks` is still
   `{ type: "upTo", max: 29 }`. With those options, `propertyCardCabinetIsOpen`
   (`species: "track"`) must return `true` at count 10 and `false` at count 11.

3. **bob-plugins tests.**
   - Run `npm ci` if `node_modules` is absent.
   - Run the focused file:
     `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-cabinet-defaults.cjs`.
     Confirm that the new test runs and passes.
   - Run the full `npm test`, which includes `build:check`. Confirm that `main.js` is
     unchanged.
   - Run `npm run docs:check`.
4. **Deploy.** Run `bob plugins sync` as bob-plugins' `AGENTS.md` requires. The deployed
   plugin code is unchanged, so this should be a no-op for `main.js`. If it refuses an
   overwrite, follow that `AGENTS.md`'s refusal procedure, never `-F`.
5. **Apply.** Include both chezmoi and bob-plugins in the final declaration. Confirm
   that chezmoi's `sase/sase.yml` still declares the `chezmoi update -a --force`
   after-commit hook. Rely on that hook to apply the config. Do not run `chezmoi update`
   or `chezmoi apply` against a stale primary checkout yourself.

Suggested commit subjects:

- chezmoi: `feat(bob-config): open Track Card Outline cabinet up to 10 records`
- bob-plugins: `docs(track-card): document the Outline ten-record default`

## Acceptance

- Bryan's Bob config carries `cabinets.track.outline: { open_up_to: 10 }`, and it parses
  through the plugin loader with no warnings.
- A Track Card whose header reads 1–10 records shows its Outline expanded on first
  paint; 11 or more stays closed. Manual toggles and `-` keys still win for the session.
- bob-plugins has a unit test that pins the 10/11 boundary. `npm test` and `docs:check`
  pass. The docs no longer say the track Outline simply starts closed under Bryan's
  config.
