---
tier: tale
title: Show the Gap Note card in Bob Mac Capture
goal:
  Every Gap Note offer bob returns after a Mac capture (start, x=, late close) shows the
  Mac card.
size: medium
decisions:
  unreadable_offer:
    ask:
      Should the capture notification flag a gap_note this Mac build can't decode, not
      drop it silently?
    choices:
      notify: Append bob's offer hint (or a can't-read line) to the capture notification
      silent:
        Drop an undecodable gap_note silently; only the vendored-vector CI test guards
        drift
    default: notify
    why:
      Today's bug looked like no offer; one notice line surfaces the next drift on day
      one
    answer: notify
proposed_by: bbugyi200.athena.1jf
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-03 08:25:46
status: wip
---

# Fix: Bob Mac Capture never shows the Gap Note card

Implements `bead:bob-cli-tp`. Evidence:
`research:202612/gap_note_prompt_missing_after_x_capture.md`.

Governing decisions: `decisions:mac-capture-is-a-thin-client` (the app decodes bob's
additive JSON tolerantly with `decodeIfPresent`; bob stays the authority),
`decisions:gap-notes-are-pin-keyed-annotations` (bob offers one optional card after a
write; skipping writes nothing).

## Root cause (verified)

Bryan's two `x=` captures on 2026-12-03 each settled a 30m gap. bob produced a correct
`gap_note.offer` both times, but Bob Mac Capture threw the offer away.

- **bob (sender, correct, unchanged).** `src/native/gap_notes/offer.rs`
  `OfferBead.running` is `#[serde(skip_serializing_if = "std::ops::Not::not")]`: the key
  is omitted whenever it is false. `docs/gap-notes.md` § Offer rule and
  `tests/fixtures/gap_notes/vectors.json` (`groups.offer[].expected`) show the same
  shape. For an `x=` tail record **both** beads are closed, so neither carries
  `running`. Reproduced with the installed bob against a scratch vault (`## Pomodoros`
  with one closed `0800-0900` MEET, `BOB_NOW=2026-12-01 12:30:00`,
  `bob capture -f json -- 'x=build'`): `offer.before` and `offer.after` have no
  `running` key.
- **Mac (receiver, the bug).** `Sources/CaptureCore/GapNoteModels.swift`
  `CaptureGapNoteBead` declares `public let running: Bool` with a synthesized decoder,
  so the key is required. Compiling that file's Codable structs with Swift on athena and
  decoding the reproduced payload fails with `keyNotFound("running")` at `offer.before`;
  adding `"running":false` to both beads decodes fine.
- **Mac (silent swallow).** `Sources/CaptureCore/CaptureModels.swift`
  (`CaptureCommandSuccess.init(from:)`, the `gapNote = (try? …) ?? nil` line) turns the
  error into `nil`. `CapturePanelModel.presentGapNoteOffer(nil)` returns false and the
  panel hides as a plain capture.
- **Why tests missed it.** Both hand-written fixtures —
  `Tests/CaptureCoreTests/GapNoteSessionTests.swift`
  (`testCaptureSuccessDecodesAdditiveOffer`) and
  `Tests/BobMacCaptureTests/CapturePanelModelTests.swift` (`gapNoteCaptureSuccessJSON`)
  — put `"running":false` on the `before` bead, which real bob never sends.

Scope: every Mac offer is affected (start, unplaced `x=`, late close), because an
offer's `before` bead is never running. Obsidian already treats a missing `running` as
false and needs no change. `running` is the only field bob omits that Swift requires:
`name`, `hue`, and `fill` are already optional in Swift, and `before`/`after` are
serialized as `null` when absent.

## Work

All Swift work is in the linked `bob-mac-capture` repo; open it with `/sase_repo` and
read its `AGENTS.md` first. The bob-cli change is documentation only.

### 1. Tolerant bead decode (Mac, `Sources/CaptureCore/GapNoteModels.swift`)

Give `CaptureGapNoteBead` explicit `CodingKeys` and a custom `init(from:)` that decodes
`name`/`hue` with `decodeIfPresent`, requires `start`/`end`/`clock`, and reads
`running = try container.decodeIfPresent(Bool.self, forKey: .running) ?? false`. Keep
the public memberwise init and synthesized `Encodable`. Follow the existing precedent in
`Sources/CaptureCore/CaptureAgendaDaySpan.swift`, whose day-span bead already decodes
`running` this way. Leave the other gap-note structs' required fields alone; bob always
emits them, and step 2's vectors test guards them.

### 2. Conformance test against bob's own vectors (Mac)

- Copy bob-cli's `tests/fixtures/gap_notes/vectors.json` byte for byte to
  `Tests/Fixtures/gap_notes/vectors.json`, and add `Tests/Fixtures/gap_notes/README.md`
  stating that bob-cli owns the file and that it must be refreshed by copying and
  verifying with `cmp`. Mirror `Tests/Fixtures/req_close/README.md`.
- Add a `CaptureCoreTests` test (for example `GapNoteOfferVectorTests.swift`) that loads
  the file through `#filePath`, following `LogRecallRankingTests.loadVectors()`. For
  every `groups.offer[]` row whose `expected` is non-null, re-serialize `expected` and
  decode it as `CaptureGapNoteOffer`. Assert `key`, `pin`, `minutes`, `open`, and that
  each bead's `running` equals the vector's value, or false when the key is absent.
  Assert the number of decoded offers equals the number of non-null rows, and that at
  least one row omits `running` on `before`, so the test cannot pass vacuously.

### 3. Make the hand-written fixtures bob-shaped (Mac)

- `GapNoteSessionTests.testCaptureSuccessDecodesAdditiveOffer`: remove `"running":false`
  from `before`, and assert `before?.running == false`. Add an `x=`-tail-shaped case
  where neither bead carries `running`, such as the reproduced payload above with MEET
  `08:00–09:00` and BUILD `12:05–12:30`, and assert the offer decodes with both beads
  not running.
- `CapturePanelModelTests.gapNoteCaptureSuccessJSON`: remove `"running":false` from
  `before`. The existing submit test that expects `gapNoteCardVisible` then serves as
  the end-to-end regression; it must fail without step 1.

### 4. Unreadable `gap_note` handling (Mac)

> [!decision] unreadable_offer = notify

- In `CaptureCommandSuccess.init(from:)`, replace the `try?` swallow for `.gapNote` with
  `do`/`catch`. On a decode error, keep `gapNote = nil` so the capture still succeeds
  and the panel still hides. Then set a new `public let gapNoteFallbackLine: String?`,
  with a defaulted `nil` parameter on the memberwise init. Its value is bob's
  `offer.display.hint`, decoded leniently through a tiny private `Decodable` that reads
  only `offer.display.hint`. When even that fails, it is a fixed line:
  `◦ Bob offered a Gap Note this Bob Mac Capture build can't read`. It stays `nil` when
  the key is absent or decodes cleanly.
- Thread the envelope's line into the capture-success notification body next to the
  requirement and jump lines in `NotificationService.successContent`. Use a defaulted
  parameter passed from the submit path, where `success` is the top-level envelope that
  carries `gap_note`. Add one line only when it is non-nil.
- Tests: a `CaptureCoreTests` decode test where an undecodable `gap_note` (for example
  `minutes` as a string) still yields a successful `CaptureCommandSuccess` with
  `gapNote == nil` and the hint line, plus a case where the fallback is the fixed line.
  Add a `NotificationServiceTests` case showing that the line is appended.

> [!decision] unreadable_offer = silent

Skip step 4 entirely; leave the `try?` line unchanged.

### 5. State the omission rule in the contract (bob-cli, `docs/gap-notes.md`)

Read the `docs.md` reference memory first. Below the offer JSON example in § Offer rule,
add one sentence: bead `name` and `hue` appear only when known and `running` only when
true, so clients treat an absent `running` as false. Do not change bob's serializer or
`tests/fixtures/gap_notes/vectors.json`. Run `just docs-check`.

## Verification

- bob-cli: `just docs-check`. No Rust changes, so no version or `CHANGELOG.md` edit
  (`decisions:bob-cli-releases-ride-a-daily-train`).
- Mac, on athena (Swift is installed): `just portable-check`, which covers `CaptureCore`
  and `CaptureCoreTests`. Run the new and changed `CaptureCoreTests` and confirm that
  step 2's test and step 3's x= case fail before step 1 and pass after it.
- Mac targets that `portable-check` cannot type-check (`Sources/BobMacCapture*`,
  `Tests/BobMacCapture*`): follow `AGENTS.md`. Use a scratch rsync copy on the mac, then
  `bundle.sh` and `just typecheck-tests`, then delete the copy. If the mac is offline,
  say the macOS targets are unverified.
- Run `Scripts/macos-ci-check` before landing. After pushing, watch the exact-SHA macOS
  run to green with `/sase_monitor`.
- Format only the changed lines (`.swift-format`: 4-space indent, 100 columns).

## Out of scope

- Changing bob's JSON (`running` omission is the documented contract).
- Obsidian (`bob-plugins`), which already decodes the payload correctly.
- Backfilling today's two gaps; Bryan can run `bob gaps note -a 0655 -- "…"` and
  `bob gaps note -a 0730 -- "…"`.
