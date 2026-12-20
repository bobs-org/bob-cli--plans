---
tier: tale
size: medium
title: Save pending writes before Cmd+R reloads Obsidian
goal:
  Stop Obsidian's app reload (Cmd+R, bound to `app:reload`) from cutting off an in-place
  save, which is what left `2026/20261220.md` at 0 bytes on 2026-12-20.
decisions:
  reload_hook:
    ask:
      Should Bob take over Obsidian's own `app:reload` command so that Cmd+R and the
      palette entry both save before reloading?
    choices:
      wrap_core:
        Cmd+R, the palette entry and any caller save first; hotkeys.json is untouched
      bob_command:
        New Bob command takes over Mod+R in hotkeys.json; the core palette entry stays
        unsafe
    default: wrap_core
    why: It protects every route to the reload without a vault config edit.
    answer: wrap_core
proposed_by: bbugyi200.athena.1p9.f0
proposed_with: claude/opus
decided_by: reviewer
decided_via: tui
create_time: 2026-12-20 13:54:18
status: wip
---

# Save pending writes before Cmd+R reloads Obsidian

Follow-up to tale `202612/restore_wiped_daily_note.md` (bead `bob-cli-11e`). That tale
restored the note and landed the vault-sync emptied-note guard (bob-cli commit
`d26dbba6b`). It left the trigger "unknown". This tale fixes the trigger, which is now
identified. All work is in the linked **bob-plugins** repo: open it with `/sase_repo`
(`sase repo open bob-plugins -r "<why>"`) and read its `AGENTS.md` first. No bob-cli
code changes.

## Root cause (evidence gathered while planning)

All times are 2026-12-20 America/New_York on the MacBook, unless marked UTC.

1. **Obsidian saves notes in place.** In Obsidian 1.15.1 (`obsidian-1.15.1.asar`,
   `app.js`), the desktop `FileSystemAdapter`'s `write` and `process` call
   `fsPromises.writeFile(path, data, "utf8")` inside a serialized adapter `queue`. There
   is no temp file and no rename. `writeFile` opens with `O_TRUNC` and then issues the
   write. Between those two steps the note is 0 bytes, and the gap lasts until the
   renderer's main thread is free to dispatch the write.
2. **Cmd+R reloads without saving.**
   - The vault's tracked `.obsidian/hotkeys.json` has bound `app:reload` to `Mod+R`
     since 2026-06-03 (`a91c9d0a1`).
   - The command is `callback: () => window.location.reload()`.
   - Obsidian's `window.onbeforeunload` returns early unless the main process reports
     `is-closing`. So the workspace `"quit"` flush never runs on a reload. That flush
     saves every dirty `TextFileView` (`dirty || saving || data !== lastSavedData`) and
     runs the vault, core-plugin and community-plugin `requestSaveConfig` debouncers.
   - Quitting (Cmd+Q) does run the flush.
3. **A reload happened at about 11:44:08.**
   - 11:44:04: walk answer `done` for `dev.md#^ref-devz-vs-bob-cli-11d`.
   - 11:44:05: `dev.md` saved by the nav leaf-switch guard's `view.save()`.
   - 11:44:08: the daily note was truncated in place and never written.
   - 11:44:09–11:44:11: Obsidian rewrote `types.json`, `core-plugins.json`,
     `appearance.json`, `app.json` and `community-plugins.json`. This is Obsidian's boot
     path: vault config load and the plugin managers call `requestSaveConfig()` every
     time they load.
   - 11:44:19 and 11:44:22: `bob-ledger-tools` and `obsidian-linter` `data.json` were
     rewritten. The linter's `loadSettings` saves on every load.
   - The renderer PID has been unchanged since 2026-12-19 16:58:08, and `obsidian.log`
     has no `Loaded updated app` line for that time (the log is in UTC). So this was not
     a crash or a relaunch; it was an in-page reload.
   - No Bob plugin, bob-cli path, vimrc mapping or cron job calls a reload. The only
     `location.reload` among installed plugins is behind the Tasks plugin's settings
     buttons. That leaves Cmd+R or the palette entry.
4. **The torn write.** The daily note was open in the main window's first tab. Bob
   writers edit an open note's editor buffer and leave the disk write to Obsidian's own
   save. The save in flight at 11:44:08 was most likely that save, but which writer
   edited the buffer can't be pinned down. The fix does not depend on it.
5. **The same signature has appeared before.**
   - `obsidian-linter/data.json` was committed empty at 11-23 05:34 and 12-17 06:08 and
     refilled 20–90 s later. Both are boot-time torn reads: the linter saves on every
     load while the main thread is saturated.
   - The 11-23 daily-note incident was a torn read of a slow save. It completed 19 s
     later with the intended content. The landed vault-sync settle step and backstop
     cover that shape.
6. **`bob-cli-11g` cannot cause a wipe.**
   - `vault.process` passes a `null` postimage to `writeFile`.
   - Node validates `data` before opening the file, so it throws `ERR_INVALID_ARG_TYPE`
     and the file keeps its bytes. Checked on Node 22.14; the Mac runs Electron 43.7.7.
   - That bead's "can null out the daily note" impact is wrong. Its empty-postimage
     hardening idea stands on its own.

The landed vault-sync guard stops a 0-byte note from being committed and spread. But it
acts only at the next sync, and it restores `HEAD`, so the in-flight edit is still lost.
Stopping the reload from tearing the save prevents the wipe itself.

## Governing decisions

I checked the decisions roster. No accepted decision governs Obsidian reloads or write
durability, so this tale cites none.

## Change: a safe reload in bob-navigation-hotkeys

### Behavior

1. **Install** (plugin load; never throws).
   - Look up `this.app.commands.commands["app:reload"]`. Obsidian resolves a command by
     id each time it runs (`executeCommandById → findCommand → executeCommand`), so
     swapping its `callback` covers hotkeys, the palette and programmatic callers.
   - If the command is missing or has no function `callback`, skip, with at most a
     `console.debug`.
   - Otherwise keep the original and install a wrapper.
   - On `onunload`, restore the original only if the command still holds our wrapper.
     Never clobber a later replacement.
2. **Trigger.**
   - If a safe reload is already pending or held, a second trigger calls the original
     immediately. A second press always forces the reload.
   - Otherwise run the flush below. When it ends clean, call the original.
   - The fast path, with nothing to flush, adds no notice and no perceptible delay.
3. **Flush pass.** Each step is best-effort and duck-typed against Obsidian internals:
   1. Save every open text-file view that Obsidian's own quit flush would save. Iterate
      `app.workspace.iterateAllLeaves`, and save any view that has a `file`, a function
      `save` and `dirty || saving || data !== lastSavedData`.
   2. Run any pending config saves that exist (`app.vault.requestSaveConfig`,
      `app.internalPlugins.requestSaveConfig`, `app.plugins.requestSaveConfig`) by
      calling their `.run()` and awaiting any promise it returns. This mirrors the quit
      flush.
   3. Drain the adapter.
      - If `app.vault.adapter.queue` is a function, await
        `adapter.queue(async () => {})`. The queue is FIFO, so this resolves after every
        earlier queued read and write, including a `writeFile` already in flight.
      - Otherwise poll every ~50 ms until no `app.vault.getFiles()` entry has
        `saving > 0`.
4. **Repeat** for up to 3 passes. Writes can chain: the cycler's dependency-ID
   normalization runs on a 400 ms debounce after `modify` events. A pass is clean when
   it found no view to save and the adapter queue promise (`adapter.promise`, when
   present) stayed the same across a short idle wait (~100 ms).
5. **Bound the flush.** The total time is capped by a named constant (~4000 ms).
   - On timeout, or on any failed save, do **not** reload. Show a sticky `Notice` naming
     the cause (and the note path if a save failed), for example "Reload held: a save is
     still running. Press ⌘R again to reload anyway."
   - Keep the held state for about 10 s, so that a second press forces the reload.
   - Catch every error and log it with `console.warn`. A flush must never hang the
     command or leave it permanently held.

> [!decision] reload_hook = bob_command Do not wrap `app:reload`. Instead register
> `bob-navigation-hotkeys:reload-app-safely` ("Reload app (save first)") with the same
> flush, and move the `Mod+R` binding from `app:reload` to it in the vault's tracked
> `~/bob/.obsidian/hotkeys.json`. Edit one key and keep the rest of the file
> byte-identical. Obsidian reloads hotkeys when that file changes, and vault-sync
> commits it. Document that the core "Reload app without saving" palette entry stays
> unprotected.

### Implementation pointers

- Follow the repo's fragment rules: edit `src/` fragments, register new ones in
  `src/fragments.json`, run `npm run build`, and never hand-edit `main.js`.
  `490-plugin-lifecycle.js` is at 943 of 1000 lines. Put the logic in a new fragment, as
  plugin mixin methods plus pure helpers, installed the way
  `690-install-plugin-mixins.js` does it. Wire only one install call and one restore
  call into the lifecycle.
- Expose the pure helpers for tests through a small `7xx-*-exports.js` fragment, like
  `716-reload-history-exports.js`. Useful helpers: the dirty-view predicate and the
  pass/clean evaluation.
- Install the wrapper early in `onload`, not only after layout-ready, so a reload
  pressed during startup is covered.

### Tests

Add `scripts/test-navigation-safe-app-reload.cjs`, using
`scripts/navigation-hotkeys-harness.cjs` (see
`scripts/test-navigation-leaf-switch-guard.cjs` for the fake-leaf style), and register
it in `package.json` `test:unit`. Cover:

- Install wraps `app:reload` and unload restores it. Unload leaves a foreign replacement
  alone. A missing command neither throws nor wraps.
- A dirty view is saved and a clean one is not. The order is save, then adapter drain,
  then the original reload.
- A deferred adapter-queue operation delays the reload until it resolves.
- Without `adapter.queue`, the reload waits on polled `saving > 0` counters.
- A save that queues a follow-up write is caught by the second pass.
- A timeout or a rejected save holds the reload and shows the notice. A second trigger
  calls the original.
- With nothing to flush, the original is called promptly and no notice appears.

### Docs

- In `docs/bob-navigation-hotkeys.md`, add a "Reloading the app (⌘R)" section next to
  "Undo history and disk reloads". Cover:
  - what the reload now waits for;
  - the hold notice and the second-press override;
  - why: Obsidian saves in place and a plain reload skips its quit flush.
- Update "Registered commands" or "Plugin facts" as the chosen branch requires.
- Regenerate the docs inventory if it changes, and run `npm run docs:check`.

### Verification and landing

1. `npm ci` if needed, then `npm run build`, `npm run build:check`, the new test file
   (`node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-navigation-safe-app-reload.cjs`),
   `npm run test:unit` and `npm run docs:check`.
2. Land one bob-plugins commit, for example
   `fix(nav): save pending writes before Cmd+R reloads Obsidian`.
3. Run `bob plugins sync`, following the AGENTS.md refusal protocol exactly; never pass
   `-F` on your own.
4. Do not reload or restart Obsidian yourself.

## Bead correction

Before touching beads, read the `sase_beads.md` reference memory with
`/sase_memory_read`. Add a note to `bob-cli-11g` with the command that memory documents;
do not edit its description or status. The note should say:

- A `null` postimage throws `ERR_INVALID_ARG_TYPE` before `open`, so it cannot truncate
  the note. That was verified against Node 22 and Obsidian 1.15.1's `adapter.process`.
- The 2026-12-20 wipe was an app reload tearing an in-place save; cite this tale.
- What remains of the bead is optional empty-postimage hardening.

Do not close it; Bryan decides.

## Non-goals

- **Making Obsidian's writes atomic** by patching `FileSystemAdapter.write`/`process` to
  temp-and-rename. This would also cover crashes, force-quits and torn reads, but it
  changes every write in the app: `btime` birthtime preservation, symlinked notes,
  watcher events. Reopen it if a 0-byte note recurs without a reload.
- **Flushing Bob plugins' in-memory queues**: the review-journal retry buffer, the stats
  append chain, the cycler's reference mutation queue, and delayed settles. Losing them
  drops an update that reconcile repairs; it is not a wipe.
- **Other follow-ups:** the task-loss guard (`bob-cli-11f`), further vault-sync changes,
  and Electron's menu Force Reload (it has no accelerator).

## Report to Bryan

- The new plugin build loads on the next app load. Make that first load a Cmd+Q and
  reopen, because the quit path saves. A Cmd+R would still be unprotected for that one
  reload.
- **How to check:**
  1. Type a character in today's note and press Cmd+R within 2 s.
  2. After the reload, the character should be on disk (`git -C ~/bob diff` shows it).
  3. In the dev console, `app.commands.commands["app:reload"].callback` should be the
     Bob wrapper (under the default `reload_hook`).
