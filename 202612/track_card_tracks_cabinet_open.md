---
tier: tale
title: Open the Track Card's Tracks cabinet unless it lists 30+ tracks
goal:
  On a Track Card, the Tracks cabinet starts open on first paint unless its field lists
  30 or more tracks.
size: small
decisions:
  field_count:
    ask:
      Should a Track Card's Tracks header and 30-track cutoff count only its own field's
      tracks (the rows it lists)?
    choices:
      field:
        Anchor's header reads `6 tracks · Status` and the cutoff compares 6; small
        plugin change
      album:
        Config and docs only; header stays `21 tracks · 2 fields` and the cutoff counts
        all fields
    default: field
    why:
      The cutoff is about the rows the cabinet lists; the header must show the number it
      compares.
    answer: field
  album_card:
    ask:
      Should the Album Card's Tracks cabinet also open on first paint when the album has
      at most 29 tracks?
    default: false
    why: The task names Track Cards; the Album Card already opens Schema by default.
    answer: false
proposed_by: bbugyi200.athena.1lm
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-09 12:31:24
status: wip
---

# Open the Track Card's Tracks cabinet by default (unless it lists 30+ tracks)

## Goal

Bob vault task `^tracks-card-track-cabinet` (in `~/bob/bob.md`): the **Tracks** cabinet
on a Track Card (for example `sase_blog_zettel/tracks/status/anchor.md`) should start
**open** on its first paint in a session, and stay closed only when it would list a very
large number of tracks: **30 or more**. Today it always starts closed, so Bryan has to
click it or press `-N` on every track page to see the choice tree.

## What already exists (verified while planning)

- Cabinet defaults come from the `cabinets:` block of Bob's config
  (`~/.config/bob/config.yml`). Resolution lives in bob-plugins
  `plugins/bob-ledger-tools/src/240wn-plugin-cabinet-defaults.js`
  (`propertyCardCabinetConfiguredRule` / `propertyCardCabinetConfiguredOpen`), and the
  first-paint latch is in `240wb-plugin-cabinet-state.js`
  (`propertyCardCabinetLatchedDefaultOpen`). A `{ open_up_to: N }` rule opens a cabinet
  iff the provider's `count` is in `1..N`. The result latches for the session, and a
  manual toggle always wins.
- Track Cards deliberately ignore broad `all.*` rules for Records and Tracks. Only an
  explicit `cabinets.track.tracks` rule can open the Tracks cabinet there.
  `scripts/test-ledger-tools-cabinet-defaults.cjs` already proves that a direct
  `track: { tracks: { open_up_to: 5 } }` rule opens at count 5 and stays closed at 6.
  **The defaults engine needs no change.**
- The Tracks provider is `plugins/bob-ledger-tools/src/241tf-plugin-cabinet-tracks.js`.
  `cabinetTracksAppliesFor` returns `{ summary, count }` with `count = tracks.total`,
  which counts the **whole album, across every tracked field**. The summary reads
  `N tracks · M fields`. That is right on an Album Card. On a Track Card, though,
  `cabinetTracksBuildBody` renders only
  `cabinetTracksBuildChoiceTree(…, current.field)`: the current field's choice tree. The
  screenshot on the task shows the mismatch: the header says `21 tracks · 2 fields`
  while the body lists the 6 Status tracks.
- `count` is consumed only by `240wl-plugin-cabinet-stack.js:240`
  (`propertyCardCabinetIsOpen(path, kind, { problems, species, count: applied.count })`).
  Nothing else reads it.
- bob-cli's album report gives each tracked field a `tracks` integer
  (`src/native/albums/tracks_sync.rs`, `TrackFieldReport.tracks` = that field's
  memberships, nested subtracks included). Every one of them is also an entry in
  `tracks.items` with `field === <key>`.
- The `cabinets:` block lives in the chezmoi-managed `home/dot_config/bob/config.yml`,
  and the live `~/.config/bob/config.yml` currently matches it byte for byte. Its `all:`
  rules use `open_up_to: 5`. The only per-type rule is `album: schema: open`.
- bob-cli's `docs/reference/plugins/*` is a gitignored mount of bob-plugins `docs/`.
  bob-cli needs **no** file changes. No memory note states the Track Card's Tracks
  header or its closed default, so no memory edits are needed.

Governing decision: `decisions:cabinets-absorb-catalogs-at-render-time`. Cabinets render
bob-owned catalogs at render time, and open/closed stays session-only view state. This
plan only changes a provider's count and summary and adds a config default. It does not
touch vault bytes, absorption, or the stored catalogs. The glossary's **Cabinet** term
("opens … when its header count is within `open_up_to`") is why the header number and
the compared count must agree.

## Work

Open both linked repos with `/sase_repo` (`sase repo open bob-plugins …`,
`sase repo open chezmoi …`) and work only in the printed paths. Read each repo's
`AGENTS.md` first. Do not edit `~/bob/bob.md`.

### 1. bob-plugins: Track Card Tracks counts its own field

> [!decision] field_count = field Do all of step 1.

> [!decision] field_count = album Skip the code and test changes in step 1. Do only the
> docs part of step 3, describing the album-wide count on both cards. Steps 2 and 4 are
> unchanged.

In `plugins/bob-ledger-tools/src/241tf-plugin-cabinet-tracks.js`,
`cabinetTracksAppliesFor`:

- When `species === "track"` and `resolved.current` is set (the existing guard already
  returns `null` without it), and the album is neither `off` nor `held`, compute the
  **field count** as the number of `albumTrackItemsForField(entry, current.field)` items
  that have a non-empty string `value`. This is exactly the set
  `cabinetTracksChoiceTree` renders, so nested subtracks are included. Return it as
  `count`.
- Make the Track Card summary say the same number, with the field's label:
  `` `${n} ${n === 1 ? "track" : "tracks"} · ${fieldLabel}` ``. Take `fieldLabel` from
  the `tracks.fields` entry whose `key === current.field` (trimmed `label`). Fall back
  to the field key.
- Keep everything else as it is: the Album Card result (`N tracks · M fields`,
  `count = total`), the `Tracks off` result, and the `held` attention (leave its summary
  and count as they are today). Keep the pending-sync attention and the `↻ Sync` action
  too. They still describe the album's sync state.
- Fix the stale header comment ("the open-by-default content provider for album cards")
  so it says that the provider serves Album and Track Cards, and that a Track Card's
  header and threshold count cover only the current field.

Tests in `scripts/test-ledger-tools-cabinet-tracks.cjs`:

- Update the "applies to a track and marks its exact choice current" test. For
  `eat/tracks/status/loved.md`, with the extra `cuisine/burgers` item, it should now
  expect `summary === "2 tracks · Status"` and `count === 2`, instead of the album-wide
  `3 tracks · 2 fields`.
- Add a nested-field case reusing the existing nested fixture (root, branch, peer, deep,
  empty). The count includes the nested subtracks, and a sibling field's items are
  excluded. Add a singular case (`1 track · <Label>`) and a label-fallback case (a field
  with no `label` shows its key).
- Keep the album-card assertions (`3 tracks · 2 fields`, `count 3`) unchanged.

Add one end-to-end defaults test, in `scripts/test-ledger-tools-cabinet-defaults.cjs` or
the tracks test file. Use a parsed config of
`{ cabinets: { track: { tracks: { open_up_to: 29 } } } }`. Feed the applied count of a
Track Card through
`propertyCardCabinetIsOpen(path, "tracks", { species: "track", count })`. Assert that it
opens at a field count of 29 and stays closed at 30. Assert that a broad `all.tracks`
rule alone still leaves it closed, which the existing test already covers, so keep that
test passing.

Then run `npm run build`; never hand-edit `main.js`. Run `npm ci` first if the lockfile
preflight asks for it.

### 2. Bryan's config: opt Track Cards in at 29

In chezmoi `home/dot_config/bob/config.yml`, inside the existing `cabinets:` block, add
a `track:` entry after `album:`:

```yaml
track:
  tracks: { open_up_to: 29 } # Track Cards: open unless the field lists 30+ tracks
```

> [!decision] album_card Also add `tracks: { open_up_to: 29 }` under the existing
> `album:` entry, next to `schema: open`, and note it in the comment.

Update the block's leading comment in one line: Track Cards ignore `all:` rules for
Records and Tracks, so they need an explicit `track:` rule. Do not change any other key.
The `all:` thresholds of 5 stay as they are.

Make the identical edit to the live `~/.config/bob/config.yml` so the deployed plugin
sees it now. `diff` the chezmoi source file against the live file and expect no output.
The two files match today, so the chezmoi commit (declared in `/sase_final`) makes a
later `chezmoi update -a --force` a no-op for this file. Validate the YAML still parses,
for example with
`python3 -I -c 'import sys,yaml; yaml.safe_load(open(sys.argv[1]))' ~/.config/bob/config.yml`,
and confirm the console shows no `ignoring invalid cabinets config` warning during the
manual check below.

### 3. bob-plugins docs (mounted into the Bob site)

- `docs/cabinets.md`:
  - Add a **Tracks** row to the "Count compared with `open_up_to`" table. On an Album
    Card, it compares every listed track across tracked fields. On a Track Card, it
    compares the current field's tracks, nested subtracks included.
  - Add Tracks to the "v1 supplies counts only for …" sentence. The code already
    supplied a Tracks count, so the docs were stale.
  - In "On Track Cards, Records and Tracks ignore …", show
    `cabinets.track.tracks: { open_up_to: N }` as the threshold form. Say that Bryan's
    config opens it up to 29.
- `docs/track-card.md`, the "## Tracks cabinet" section: document the
  `N tracks · <Field>` header on a Track Card. Replace "It is closed by default on a
  Track Card …" with the accurate rule. Without an explicit `cabinets.track.tracks` rule
  it starts closed, and broad rules are still ignored. A `{ open_up_to: N }` rule
  compares the current field's track count.
- `docs/albums.md` (Album Card `N tracks · M fields`) stays as it is. Touch it only if
  `album_card` is answered yes, to mention the default.
- Run `npm run docs:check`.

### 4. Verify and deploy

- In bob-plugins: run
  `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-cabinet-tracks.cjs scripts/test-ledger-tools-cabinet-defaults.cjs`,
  then the full `npm test`, then `npm run validate`. All must pass. If an unrelated
  suite fails, compare against a clean `origin/master` run before claiming it is
  pre-existing.
- Run `bob plugins sync`. Follow bob-plugins `AGENTS.md` if it refuses: never pass `-F`
  on your own.
- Manual check if Obsidian is reachable; otherwise say it was skipped. Reload Bob Ledger
  Tools and open `sase_blog_zettel/tracks/status/anchor.md`. The Tracks cabinet should
  be open on first paint, with a header of `6 tracks · Status`. Clicking it closed
  should hold for the session. The Album Card's Tracks cabinet should be unchanged,
  closed unless `album_card` is answered yes.

## Out of scope

- Album Card Records/Tracks layout, Track Card Records defaults
  (`cabinets.track.records`), and the `all:` thresholds.
- Changing how branches inside the choice tree fold. The current ancestor branch stays
  open, as it is today.
- Any bob-cli code, CLI, JSON contract, or release-train change.
