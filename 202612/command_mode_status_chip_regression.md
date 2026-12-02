---
tier: tale
title: Restore the Command Mode status-bar chip broken by s9.14.1.5
goal:
  Command Mode and command-chip runs light the status-bar chip at 400 ms again, with a
  ticking clock and a fading settle, exactly as before s9, while idle chip timer wakeups
  stay at zero.
size: small
proposed_by: bbugyi200.athena.1j8
proposed_with: claude/opus
create_time: 2026-12-02 15:36:52
status: wip
---

# Restore the Command Mode status-bar chip broken by s9.14.1.5

## Verdict

Bryan's suspicion is **confirmed**. One s9 change made a visible UX regression in
Command Mode and command chips, although s9 was meant to change only performance.

- Culprit: bob-plugins commit `85c49bff` ("feat(bob-command-mode): poll the status chip
  only while a run is live"), phase `bob-cli-s9.14.1.5` (under `bob-cli-s9.14`, "Plugin
  startup and background work").
- It is the only s9 commit that touched `plugins/bob-command-mode`.
- The bob-chips s9 commits (`dd116906`, `78dcf65f`) changed Live Preview widget
  rendering only. They do not touch the run or status path.
- "The footer" is the status-bar run indicator (`.bob-cmd-chip`). Every run the Command
  Mode engine owns lights it: sheet, palette, toast actions, and command chips via
  `api.commandMode`.

## Root cause

`commandModeChipTimerHost()` in `plugins/bob-command-mode/src/090-plugin.js` (around
lines 316-333) builds a fallback timer host by storing the global timer functions as
properties of a plain object:

```js
const fallback = {
  setInterval: typeof setInterval === "function" ? setInterval : null,
  clearInterval: typeof clearInterval === "function" ? clearInterval : () => {},
  setTimeout: typeof setTimeout === "function" ? setTimeout : null,
  clearTimeout: typeof clearTimeout === "function" ? clearTimeout : () => {},
  now: fallbackNow,
};
```

It then calls them as methods, `host.setInterval(...)` and `host.setTimeout(...)`, in
`commandModeArmStatusChipInterval` and `commandModeArmStatusChipTimeout`. The clear
paths call `host.clearInterval(...)` and `host.clearTimeout(...)` the same way.

Obsidian's renderer uses Blink's timers. Blink's `setTimeout`, `setInterval`,
`clearTimeout`, and `clearInterval` are WebIDL operations on `Window`. Called with a
receiver that is not a Window, they throw `TypeError: Illegal invocation`.

So in Obsidian every attempt to arm the reveal timeout, the 250 ms poll, or the settle
expiry throws. `commandModeFireEvent` and the sequence hooks swallow the error ("Chip
polling must never break finalization"), so it fails silently.

The unit tests never caught this. They always inject `plugin.commandModeChipTimers`,
whose methods are `.bind(injected)`. Node's own timers ignore the receiver. The broken
fallback path never runs under test.

## Evidence (reproduced in real Obsidian 1.15, Electron renderer)

- In headless Chromium and in the Obsidian renderer,
  `({ setTimeout }).setTimeout(() => {}, 1)` throws `TypeError: Illegal invocation`.
  Global `setTimeout` returns a number, so it is Blink's timer, not Node's.
- In the current build, `plugin.commandModeChipTimerHost().setTimeout(() => {}, 1)`
  throws `TypeError: Illegal invocation`.
- Scratch vault, stub `bob` whose `e2e sleep` sleeps 2 s, status-bar class sampled every
  25 ms:
  - **Single run (`commandModeRunner.run`):**
    - Pre-change build (`85c49bff^`): chip shown at ~590 ms, clock ticks 0:00 → 0:01,
      `is-settled.is-completed` at ~2050 ms, `is-leaving` at ~3350 ms, hidden at ~3860
      ms.
    - Current build: the chip **never appears**, during the run or after it.
  - **Two-step `&&` chip
    (`api.commandMode.runText("bob e2e sleep && bob e2e sleep")`):**
    - Pre-change build: shown at ~580 ms, clock ticks every second, settle fades and
      hides at ~5840 ms.
    - Current build: first shown at ~2036 ms, only when step 1 finishes and a run event
      happens to repaint. The clock **freezes** at 0:02 during step 2. The ✓ settle
      **never fades**; it is still visible 3 s later and stays until the next run.
- Also affected: `onload` ends with an unguarded `this.commandModeSyncStatusChip()`
  (around line 87). After `adoptUnfinished()` it tries to arm the interval for an
  adopted live run. So reloading Obsidian while a `bob` run is still live makes `onload`
  throw, and the "adopted after reload" indicator never shows.

Audit of the other s9 timer refactors: the ledger-tools minute ticker, burst-refresh
coordinator, day-ribbon tick, and stats-span flash all call timers as plain functions or
through `.bind(window)`. They are safe. The defect is confined to
`commandModeChipTimerHost()`.

## Goal

Restore the pre-s9 status-chip UX exactly as `docs/bob-command-mode.md` ("Feedback")
documents it:

- The chip appears once a run has lasted 400 ms.
- Its clock ticks while visible.
- A finished run briefly shows its outcome glyph, then fades.
- Sequences show N/M with a live wall clock.

Keep the s9 optimization: zero chip timer wakeups while idle, the 250 ms poll only while
a chip is visible, and one-shot reveal and settle timeouts.

Non-goals:

- Do not go back to an always-on interval.
- Do not change `CM_CHIP_REVEAL_MS`, `CM_CHIP_SETTLE_MS`, `CM_CHIP_LEAVE_MS`, or
  `CM_CHIP_POLL_MS`.
- Do not change any other plugin.

No recorded decision governs the Command Mode status chip. This work changes no bob-cli
code, so `decisions:bob-cli-releases-ride-a-daily-train` is not engaged; no version or
changelog edits.

## Work (in the bob-plugins linked repo)

Open it with `/sase_repo` (`sase repo open bob-plugins -r "..."`) and read its
`AGENTS.md`. `bob-command-mode` is a fragment-built plugin: edit `src/` fragments, run
`npm run build`, and never hand-edit `main.js`.

### 1. Fix the fallback timer host

In `plugins/bob-command-mode/src/090-plugin.js` `commandModeChipTimerHost()`:

- Replace the stored global references with wrappers that call the globals as plain
  functions, so the receiver is never a plain object. For example:
  `setInterval: typeof setInterval === "function" ? (fn, ms) => setInterval(fn, ms) : null`,
  `clearInterval: (id) => { if (typeof clearInterval === "function") clearInterval(id); }`,
  and the same for `setTimeout` and `clearTimeout`.
- Keep the lookup of the globals at call time, as today, so tests can still swap them.
- Keep the injected-host branch with its `.bind(injected)` behavior unchanged.

### 2. Stop silent failures

- `commandModeArmStatusChipInterval` and `commandModeArmStatusChipTimeout` must not
  throw out of `commandModeSyncStatusChip`.
- Wrap only the host timer call. On failure:
  - leave the handle `null`, and clear `commandModeStatusTimeoutMs` on the timeout path;
  - `console.warn` once per plugin instance (for example, guarded by
    `this.commandModeChipTimerWarned`) with a short
    `[bob-command-mode] status chip timer` message and the error.
- Wrap the trailing `this.commandModeSyncStatusChip()` in `onload` in `try`/`catch`,
  like the other call sites, so an adopted live run can never make `onload` throw.
- No other behavior change.

### 3. Regression test that exercises the real fallback path (red → green)

In `scripts/test-command-mode-status-chip.cjs`, add a test that does not inject full
fake timers.

- Save the originals of `globalThis.setTimeout`, `setInterval`, `clearTimeout`, and
  `clearInterval`. Replace them with Blink-strict fakes:
  - each throws `new TypeError("Illegal invocation")` when `this` is neither `undefined`
    nor `globalThis`;
  - otherwise each records its callback in a manual queue the test fires.
- Inject only a clock: `plugin.commandModeChipTimers = { now: () => fakeNow }`. Every
  timer call then takes the fallback path.
- Restore the originals in `finally`, and keep the test synchronous.
- Drive one run through `commandModeFireEvent` as the existing "first run arms a reveal
  timeout" test does, and assert:
  - no throw;
  - the reveal timeout is armed at `CM_CHIP_REVEAL_MS`;
  - after firing it, the chip is visible and exactly one interval at `CM_CHIP_POLL_MS`
    is armed;
  - after the run finishes, a settle timeout is armed;
  - firing it adds `is-leaving`, and firing again hides the chip with every handle
    cleared.
- Add a second case: a sequence snapshot older than the reveal threshold paints
  immediately and arms the interval.
- Confirm the new test **fails** on the unfixed source before applying step 1, and
  passes after.

### 4. Real-Obsidian acceptance script

Add `scripts/obsidian-command-mode-status-chip-e2e.cjs`.

- Model it on `scripts/obsidian-command-mode-tab-e2e.cjs`: scratch vault and profile
  under one temp root, stub `bob` named by the plugin's `bobPath` setting, CDP
  `Runtime.evaluate`, trust-prompt dismissal, and a `--self-test` offline mode.
- Fixture catalog: one `reads`/`run`/`action` entry `e2e sleep` (stub:
  `sleep 2; echo done`).
- Spawn Obsidian with these environment settings:
  - `XDG_STATE_HOME` set to the scratch root, so run records never land in the real
    `~/.local/state/bob-cli/command-mode/runs/`;
  - a **short** `TMPDIR` such as `/tmp`. Under a long agent TMPDIR, Chromium aborts with
    "Socket path too long … SingletonSocket".
- In-page, sample the `.bob-cmd-chip` display, class list, and clock every 25 ms.
- Assert for a single `commandModeRunner.run(["e2e","sleep"])`:
  - the chip shows by 1000 ms;
  - the clock reaches `0:01` while running;
  - `is-settled.is-completed` appears after finish;
  - the chip is hidden within `CM_CHIP_SETTLE_MS + 1000` ms of finish.
- Assert for `api.commandMode.runText("bob e2e sleep && bob e2e sleep")`:
  - the chip shows by 1000 ms;
  - the clock advances during step 2;
  - the chip hides after the settle window.
- Assert that `plugin.commandModeChipTimerHost().setTimeout(() => {}, 1)` does not
  throw.
- Print a JSON report, as the Tab e2e does.
- Run it on athena:
  `xvfb-run -a node --experimental-websocket scripts/obsidian-command-mode-status-chip-e2e.cjs`,
  with `OBSIDIAN_BIN` or `--executable` pointing at the Electron binary, for example
  `/snap/obsidian/current/app/obsidian`, not the snap CLI shim.
- Confirm it **fails** against the pre-fix build and **passes** after.
- Add one sentence naming the script to the Command Mode area of
  `docs/develop/validation.md`. That page is already over its word budget (a warning,
  not a failure), so keep the addition to a sentence.

### 5. Build, verify, deploy

- `npm run build`, `npm run build:check`,
  `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-command-mode-status-chip.cjs`,
  then `npm test` and `npm run docs:check`.
- Run the step 4 e2e under `xvfb-run`.
- Run `bob plugins sync` and confirm that the vault's deployed
  `bob-command-mode/main.js` contains the fixed wrappers. If sync refuses to overwrite
  another checkout's deploy, follow the repo `AGENTS.md` procedure, never `-F` on your
  own.

### 6. Record the regression on the epic

Append a note to `bob-cli-s9` with `sase bead note`, so the in-progress s9.18
before/after acceptance accounts for it. The note says:

- `DISCOVERED ISSUE (fixed)`: s9.14.1.5's `85c49bff` stored global timers on a plain
  object, Blink threw "Illegal invocation", and the Command Mode status-bar chip stopped
  appearing (sequences: late, frozen clock, stuck settle);
- the fix commit;
- the new e2e script name;
- that the s9 profiling harness measures CPU, not chip visibility, which is why
  acceptance missed it.

Do not change any bead's status.

## Acceptance

- In real Obsidian, a 2 s Command Mode or command-chip run shows the status-bar chip by
  ~0.4-1.0 s. The clock ticks, the run settles with its outcome glyph, and the chip
  fades within the settle window. A two-step `&&` chip behaves the same with N/M and a
  live clock.
- While idle, the chip has no live timer handles: `commandModeStatusTimer` and
  `commandModeStatusTimeout` are both `null`. The existing "zero wakeups" test still
  passes.
- The new unit test fails before the fix and passes after. The new e2e passes on athena.
- `npm test`, `npm run build:check`, and `npm run docs:check` pass, and the fix is
  deployed with `bob plugins sync`.
