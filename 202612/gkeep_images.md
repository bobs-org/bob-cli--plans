---
tier: tale
title: Bring Google Keep images into the vault
goal:
  A Keep note with a picture becomes a task that shows the picture, opens it with Z, and
  is archived in Keep only after the picture is safely in the vault.
size: medium
decisions:
  ocr:
    ask: What should happen to the text Keep reads out of a picture that bob copied?
    choices:
      drop:
        Leave it out; the picture shows the words, but vault search will not find them
      keep: Nest it under the picture as today; one screenshot added 38 lines
    default: drop
    why:
      The picture now says the same thing, and broken OCR lines bury the rest of the
      task
    answer: drop
proposed_by: bbugyi200.apollo.iv
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-14 18:27:12
status: wip
---

# Bring Google Keep images into the vault

This completes `^fix-images-gkeep` in `bob.md`. The task asks that the image be rendered
the way `%c` renders one, and that `Z` work on that line.

## Cause

`bob gkeep pull` never downloads media. The snapshot op in `scripts/gkeep_adapter.py`
sends only an attachment's kind and OCR text, and `attachment_summary` in
`src/native/gkeep/render.rs` writes `📎 1 image stays in Google Keep`. That is the
documented limit in `docs/gkeep.md` ("Known limits"), not a regression. `Z` has nothing
to open because the line holds no image link.

gkeepapi 0.17.1, which is already pinned, can fetch media: `MediaAPI` in its
`__init__.py` answers with a redirect to the file. The `keep-it-markdown` exporter
fetches that redirect with a plain unauthenticated GET and gets the type from the bytes.

## Result

```markdown
- [ ] #task Use for "Slop that alters joke"! [💡](… "Open in Google Keep")
      [created::2026-12-14]
  - https://www.google.com/search?…
  - ![[img/20261214_163012_keep.jpg|400]]
```

```text
Google Keep → gkeep_inbox.md · 2 to pull

  ✓ Use for "Slop that alters joke"!  written · 1 image · archived
  ! Receipt  image download failed (network) · left in Keep for the next pull

! 1 written · 1 image · 1 archived · 0 skipped
```

- One bullet per picture, in Keep's order, where the 📎 line sits today. The embed is
  exactly what `%c` writes, so `Z` needs no new key handling. These are ordinary note
  bullets under `decisions:task-block-anatomy`.
- Images and drawings are copied. Audio and other files keep the 📎 line, which then
  counts only what stayed behind.
- Name: `img/YYYYMMDD_HHMMSS_keep.<ext>`, from the time the picture was added to Keep
  (else the note's created time) in Bob's day zone. It sorts beside existing
  screenshots. The shared `%c` planner already reuses identical files and adds a hash
  suffix on a name clash.

> [!decision] ocr = drop A copied picture gets no OCR children.

> [!decision] ocr = keep OCR lines nest one level under their own picture, escaped as
> today.

In both cases, OCR still appears under any picture that was not copied.

## When a picture can't be copied

| Case                                                                                                          | Outcome                                                                                                              |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Network, timeout, HTTP 401, 408, 429 or 5xx, short download, not finished uploading, adapter crash            | Nothing is written for that note. It stays in Keep for the next pull; exit 1                                         |
| HTTP 403, 404, 410, not a picture bob can decode, at the 95 MiB sync limit, ignored by the vault `.gitignore` | The task is written with `⚠️ 1 image stays in Google Keep (<kind>): <message>` in the picture's place, then archived |
| `-I`, `--no-images`                                                                                           | Today's behavior: the 📎 line plus OCR, no download                                                                  |

This mirrors the retryable and permanent split that URL clips already use. Notes without
pictures are never held up by a picture failure. `-I` is the way out if Google breaks
the media endpoint, and the held-note message names it.

## Work in bob-cli

1. **Adapter** (`scripts/gkeep_adapter.py`).
   - Snapshot attachments gain `id`, `mimetype`, `width`, `height`, `byte_size`, and
     `created`, all optional on the Rust side.
   - A new `media` op takes `{note_id, attachment_ids}` rows and an `out_dir`, and
     returns one result per attachment: file name, byte count, and SHA-256, or
     `{kind, message, retryable}`. One failure never fails the batch.
   - Ask the media endpoint without following redirects. Handle 401 with one token
     refresh, and 429 with the existing bounded retry rule. Fetch the redirect over
     https only, in a separate session that never carries the Keep token. Stream to a
     file with connect and read timeouts, stop at the size limit, and compare with
     `Content-Length`. Accept a direct 200 body too. Signed links never reach errors or
     logs.
   - The archive guard also compares attachment ids when Rust sends them, so a picture
     swapped mid-pull keeps the note in Keep.
   - Cover every branch in `--self-test` with stubs.

2. **New module `src/native/gkeep/images.rs`.** Keep `pull.rs` to call sites.
   - Download before the vault lock, beside the clip pre-pass, with one adapter call for
     all planned writes. Use a private temp directory that is always removed. Spinner:
     `Copying 2 images from Google Keep`.
   - Check size and hash, then identify the type and dimensions with the `image` crate.
     If the picture is smaller than Keep says the original is, keep it and warn.
   - Plan and save inside the vault lock through a small `pub(crate)` entry point over
     `plan_attachments` and `ClipPlan::save_all_refs`, one picture at a time so one bad
     file cannot sink the others. Do not write a second copy path.
   - Save pictures before the prepared receipt and the note, so a link never points at a
     missing file. A drop guard removes files this run created if the run stops before
     the note is renamed into place. After a hard crash the next pull reuses them.

3. **Pull transaction** (`pull.rs`, `imports.rs`, `plan.rs`).
   - Pass picture results to both render passes, including the re-render after the note
     changed underneath the pull.
   - Held notes leave the write set before the transaction is built. An empty write set
     must skip the transaction, because a receipt with no entries is invalid, and must
     not require the target note.
   - If planning under the lock produces a write whose pictures were never fetched, hold
     that note.
   - Receipts gain an optional `attachments` list (Keep attachment id, plus path and
     hash when copied). Absent means an older import. Schema stays 1.
   - Re-hash each picture before a receipt is marked verified. Commit pictures with the
     note and receipt, including when recovering an uncommitted receipt.
   - If recovery finds a picture missing, finish the receipt without that attachment id.
     The next rule then imports it again instead of blocking every pull.
   - A note whose text matches a receipt but which has an attachment id the receipt does
     not list is `revised`, not `pending`. Today a picture added after import would be
     archived unseen. Older receipts keep today's behavior.

4. **Origin.** Append an origin event per picture with `via: "gkeep"` and the note's
   Keep URL; skip it when the note has no URL. `attachments/origin.rs` treats `gkeep`
   like `gmail`: state `external`, never probed. A failed append is a warning.

5. **Output.**
   - Pull rows and the summary show image counts, omitted at zero. Held and ⚠️ rows use
     the wording above, never "verification failed".
   - `pull -d` downloads to the temp directory and previews the exact embeds, then
     discards the files. It writes nothing to the vault, and it doubles as a safe live
     check.
   - Pull JSON adds `images` per note and `summary.images`. `list` shows `🖼 n` for
     pictures a pull will copy and `📎 n` for what stays, and its JSON adds `images`.
     All additive, so this is a plain `feat(gkeep):` under
     `decisions:bob-cli-releases-ride-a-daily-train`.
   - Add `-I, --no-images` in alphabetical order with clear help.

6. **Docs.** Update `docs/gkeep.md` (pull, rendering, receipts, failure matrix, JSON,
   known limits), `docs/attachments.md` (`gkeep` origins), and
   `docs/guides/drain-google-keep.md`. Regenerate references with `just docs-gen`.

## Work in bob-plugins

Open it with `/sase_repo`. The viewer labels every `external` origin as Gmail, which
would be wrong here. In `plugins/bob-navigation-hotkeys/src/207a-image-zoom-origin.js`,
choose the wording by `origin.via`:

| Surface       | Gmail (unchanged)                           | Keep                                         |
| ------------- | ------------------------------------------- | -------------------------------------------- |
| Origin suffix | `Gmail thread`                              | `Google Keep note`                           |
| `y` chip      | `copy Gmail link`                           | `copy Keep link`                             |
| `r` refusal   | `Gmail attachment has no local source path` | `Google Keep image has no local source path` |

An `external` origin with no known `via` keeps the Gmail wording. Update
`docs/image-zoom.md`, bump the plugin version, build, and run `bob plugins sync`.

## Tests

- Render: one and several pictures, picture-only note, drawing, mixed picture and audio,
  ⚠️ line, `-I`, and OCR under each case.
- Pull with the fake adapter, extended to drop files into `out_dir`: saved bytes, embed,
  receipt, commit contents, and origin event; name clash and reuse; retryable failure
  holding only its own note; every note held; permanent failure; `-d` leaving the vault
  byte-identical; `-I` making no `media` call.
- Recovery, reusing the existing fault hooks: failure after prepare leaves no stray
  pictures; failure after target install, verify, and receipt recovers with the pictures
  committed and no duplicate task; missing picture at recovery.
- Planner: picture added after import is revised; older receipts stay pending.
- Plugin: origin wording for both sources, and `Z` resolving an indented Keep embed.
- Gates: `just check`, `just check-adapter`, `just docs-check`, and in bob-plugins
  `npm test`, `npm run validate`, and `npm run docs:check`.

## Not included

- The three old `📎 1 image stays in Google Keep` lines stay. All three tasks are closed
  and their 💡 links still open the notes.
- Audio import, and any change to when pulls run.

## Live check for Bryan

`docs/gkeep.md` reserves live Keep runs for Bryan, so no agent runs this step, and the
real media endpoint is untested until then. Add a picture to a Keep note, run
`bob gkeep pull -d` to prove the download, then `bob gkeep pull`, and press `Z` on the
picture. Leave `^fix-images-gkeep` open until that passes.
