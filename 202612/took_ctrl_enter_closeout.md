---
tier: tale
title: Fix Took desktop bob resolution, unnamed row receipts, and land bob-cli-109.5.1
goal:
  Took Ctrl+Enter finds bob on macOS GUI Obsidian, accepts unnamed recorded rows
  cleanly, and closes epic bob-cli-109.5.1 plus parent phase bob-cli-109.5.
size: small
proposed_by: bbugyi200.apollo.bob-cli-109.5.1.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-109.5.1
status: done
---

- **PARENT:**
  [202612/took_ctrl_enter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_ctrl_enter.md)
- **BEAD:**
  [bob-cli-109.5.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-109/bob-cli-109.5.1.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-109.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.1.land.md)
- **COMMITS:**
  - [b44661e](https://github.com/bobs-org/bob-plugins/commit/b44661ec945db389c91e0107d18701e0e7b8d96f)
    — fix(task-status-cycler): accept unnamed Took receipts

# Finish Took Ctrl+Enter desktop binary discovery, unnamed row receipts, and closeout

Complete the two remaining defects found during the `bob-cli-109.5.1` landing audit of
`plan:202612/took_ctrl_enter.md`, then close epic `bob-cli-109.5.1` and its parent phase
`bob-cli-109.5`.

Governing decisions: `decisions:bob-cli-releases-ride-a-daily-train`,
`decisions:today-is-read-from-the-ledger`,
`decisions:task-lines-carry-birth-and-close-minutes`,
`decisions:unblocked-tasks-are-offered`, `decisions:answering-advances-the-walk`,
`decisions:successor-jump-parks-the-walk`, `decisions:q-and-ctrl-bracket-mirror-esc`,
`decisions:bob-owns-recurring-occurrence-spawn`,
`decisions:consumption-keeps-notes-and-recorded-time`,
`decisions:named-clock-pins-record-their-placeholder`,
`decisions:off-clock-note-defaults-filter-by-task-type`.

Do not edit `Cargo.toml` versions, `CHANGELOG.md`, Mac Capture, capture grammar, or SASE
memory files. The two approved Took decision strands belong to outer epic
`bob-cli-109`'s land agent.

## 1. Fix desktop `bob` executable discovery and bare `DATE` env

Open `bob-plugins` with
`sase repo open bob-plugins -r "Fix Took desktop bob resolution and unnamed row receipt"`
and read its `AGENTS.md` before editing.

In `plugins/task-status-cycler/src/164-plugin-completion-took.js`:

- `cyclerTookCaptureExecutableInfo` currently walks only `process.env.PATH`. GUI
  Obsidian on macOS runs with a stripped `PATH` (`/usr/bin:/bin:/usr/sbin:/sbin`) that
  omits `~/.cargo/bin`, `~/.local/bin`, `/opt/homebrew/bin`, and `/usr/local/bin`,
  causing `openTookCaptureBeforeClose` to silently return `bypass("bob_unavailable")` on
  macOS.
- Update `cyclerTookCaptureExecutableInfo(injected = {}, app = null)` (keeping callers
  passing one argument working) and pass `this.app` from its callers in
  `164-plugin-completion-took.js` and `164a-plugin-completion-took-settle.js`. Resolve
  `bob` in this order:
  1. `injected.resolveBobExecutable()` when provided (test override).
  2. Configured `stats.bob_path` from `bob-ledger-tools`'s `api.stats.bobPath()` when it
     returns `{ path, source: "config" }` with a non-empty path (matching
     `plugins/bob-ledger-tools/src/236-plugin-stats-data.js` and
     `plugins/bob-command-mode/src/090-plugin.js`).
  3. `env.PATH` (using `injected.env` when supplied, else `process.env`) so explicit
     shell or test overrides such as `BOB_TOOK_TEST_BIN` continue to win.
  4. Standard desktop install candidates (`~/.cargo/bin/bob`, `~/.local/bin/bob`,
     `/opt/homebrew/bin/bob`, `/usr/local/bin/bob`), resolving `home` from
     `injected.home`, `os.homedir()`, or `env.HOME`, and skipping home-relative entries
     when home is empty so no cwd-relative path is ever probed.
- For every filesystem candidate (steps 2–4), keep the existing `statSync.isFile()`,
  non-Windows `X_OK` access check, `realpathSync`, and
  `[real, actual.dev, actual.ino, actual.size, actual.mtimeMs, actual.ctimeMs].join("|")`
  identity fingerprint so binary replacement and path changes still invalidate
  `_tookCaptureCapability` and trigger `bob-replaced`.
- In both `runTookCaptureProcess` (`164-plugin-completion-took.js`) and
  `runTookCaptureCommit` (`164a-plugin-completion-took-settle.js`), drop bare
  `DATE=date` / `DATE=gdate` from the child environment (mirroring
  `bobSpawnWithoutBareDateCommand` in `236-plugin-stats-data.js`) while leaving any
  explicit clock override untouched.

Add unit tests in `scripts/test-task-status-cycler-took-capture.cjs` covering:

- fallback candidate resolution when `PATH` has no `bob`,
- `PATH` taking precedence over fallback candidates when no `stats.bob_path` is
  configured,
- configured `api.stats.bobPath()` (`source: "config"`) taking precedence over `PATH`
  and fallback candidates, and
- bare `DATE=gdate` / `DATE=date` removal with explicit `DATE` values preserved.

## 2. Accept unnamed recorded Took rows in settlement receipts

In `plugins/task-status-cycler/src/164a-plugin-completion-took-settle.js`:

- `cyclerTookCaptureCommitReceipt` currently checks
  `if (typeof took.row.name !== "string" || !took.row.name.trim()) return null;`.
- In `bob-cli` (`src/native/capture/took/assemble.rs::settle_row_name`), an untyped task
  under an unnamed placeholder `- [ ] ()` is eligible and legitimately commits
  `- [x] (**HHMM-HHMM** [t:: Nm])` with `took.row.name === ""`. Rejecting `""` turns a
  committed Bob write into a false failure, skips refreshing open daily-note editors,
  skips recording the same-day take-back receipt, and surfaces a false error notice.
- Relax the check to `if (typeof took.row.name !== "string") return null;`. Keep the
  existing `"Pomodoro"` fallback in take-back messages when `receipt.name` is empty.

Add tests covering unnamed rows:

- In `scripts/test-task-status-cycler-took-settle.cjs`: verify a recorded commit with
  `row.name === ""` succeeds (`status: "recorded"`), refreshes unchanged open daily
  views, restores cleanly on untouched same-day reopen, and reports
  `"Pomodoro 14:50–14:55 stays recorded (edited since)."` when edited since.
- In `scripts/test-task-status-cycler-took-links.cjs` (under
  `if (process.env.BOB_TOOK_TEST_BIN)`): verify an untyped task under `- [ ] ()` records
  `- [x] (**1450-1455** [t:: 5m])`, refreshes the editor, and restores cleanly on
  same-day linked reopen against a locally built `bob`.

## 3. Build, verify, and deploy `bob-plugins`

- Keep every hand-edited fragment at or below 1,000 lines and
  `task-status-cycler/main.js` within `scripts/plugin-bundle-budgets.json`.
- Run `npm ci` if `node_modules` is absent, then `npm run build`, `npm run build:check`,
  `npm run validate`, `npm test`, and `npm run docs:check` inside `bob-plugins`.
- Build `bob` locally in `bob-cli` with `cargo build --bin bob` and run the disk-backed
  real-`bob` Took links suite with
  `BOB_TOOK_TEST_BIN="${CARGO_TARGET_DIR:-$PWD/target}/debug/bob" node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-task-status-cycler-took-links.cjs`
  inside `bob-plugins`.
- Deploy updated plugin bundles with `bob plugins sync` (without `-F`; follow
  `docs/develop/deployment.md` if protected).

## 4. Close epic `bob-cli-109.5.1` and parent phase `bob-cli-109.5`

Complete the landing closeout in this same turn (do not wait for push or CI):

1. Run `sase bead epic-symbols bob-cli-109.5.1`. Resolve or re-key every listed
   `--epic-symbol` entry (none currently exist).
2. Close epic `bob-cli-109.5.1` normally (never `--force`) with:
   `sase bead close bob-cli-109.5.1 --note "<concise summary of verified fixes, build/tests/sync, and lander audit>"`.
3. Run `just symvision` if available (`bob-cli`'s `justfile` currently defines no
   `symvision` recipe; confirm with `just --list`).
4. Open `plans` with
   `sase repo open plans -r "Set status: done on bob-cli-109.5.1 epic plan"` and set
   `status: done` in the frontmatter of `202612/took_ctrl_enter.md` (the PLAN path shown
   by `sase bead read bob-cli-109.5.1`).
5. Inspect linked `parent_bead` `bob-cli-109.5` (a phase bead under `bob-cli-109`). Run
   `sase bead epic-symbols bob-cli-109.5` to confirm no `--epic-symbol` entries remain,
   verify that `bob-cli-109.5.1` plus this tale satisfied all requirements of
   `bob-cli-109.5` (`plan:202612/took_card.md` §§5, 6.1, 6.3, 7.5), and close ONLY
   `bob-cli-109.5` normally (never `--force`) with:
   `sase bead close bob-cli-109.5 --note "<what you verified>"`. Leave `bob-cli-109`
   open for its already-waiting land agent.
6. End the turn through `/sase_final`, declaring `commit` for every modified repository
   (`bob-plugins`, `plans`, and the primary repository if modified).
