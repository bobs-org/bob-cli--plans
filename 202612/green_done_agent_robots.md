---
tier: tale
title: Green robots on task links whose agent has finished
goal:
  "A finished agent stands out at a glance on any task link: its robot is green, while
  the robots of working and queued agents stay grey."
size: small
decisions:
  failed_robot:
    ask: Should a failed agent's robot turn fully red too?
    choices:
      badge: No change; the robot stays grey with today's red ✕
      robot: The whole mark turns red, so every ended run shows its result in color
    default: badge
    why: you asked for green, and the red ✕ already stands out
    answer: robot
proposed_by: bbugyi200.apollo.bob-cli-17t
proposed_with: claude/opus
bead: bob-cli-17t
decided_by: reviewer
decided_via: tui
create_time: 2026-12-26 08:27:17
status: wip
---

- **BEAD:**
  [bob-cli-17t](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-17t/README.md)

# Green robots on task links whose agent has finished

## Why

The robot after a task link already tells a finished agent (`✓` badge) from a working
one (`●` badge). But both are painted in the same grey, so telling them apart means
reading a badge about 8 pixels wide. In the screenshot on the bead, the two finished
agents (`sase#^q-24x-vs-24h` and `bob#^fix-flakey-rotten-log-prompt`) look almost the
same as the four working ones around them.

## What Bryan will see

| Agent                                                                 | Robot                                   | Badge                |
| --------------------------------------------------------------------- | --------------------------------------- | -------------------- |
| Queued, held, working, or checking                                    | grey, as today                          | grey, as today       |
| **Finished, ready to review**                                         | **green**                               | **green `✓`**        |
| **Finished with a warning** (no evidence, or it missed a task change) | **green**                               | amber `✓`, as today  |
| Needs you                                                             | accent color in a capsule, as today     | accent `?`, as today |
| Failed                                                                | grey, as today (see the decision below) | red `✕`, as today    |
| Accepted, dropped, or declined                                        | no robot, as today                      | none                 |

- **The robot says whether the agent is done; the badge says how it went.** So a finish
  with a warning still gets a green robot and keeps its amber check.
- **The green matches the footer.** The `Agents 5 · REVIEW 5` footer already uses green
  for this same group of tasks, so the links and the footer now agree.
- **Nothing moves.** The size, spacing, `@athena` tag, tooltip, and click stay the same.
  The hover halo behind a finished robot turns green with it.
- **It works everywhere the mark does:** Live Preview, Reading view, embeds, hover
  previews, and query results. They all share one style.
- **Color is never the only signal.** The `✓` stays, and high-contrast mode still draws
  every robot in the system text color.

I mocked this up in light and dark at real size. In light mode the footer's exact green
is too dark to stand out from grey on lines this thin, and Obsidian's plain green is too
pale on white (2.6:1). The plan uses the same hue one step brighter than the footer. It
measures at least 3.2:1 on every light row color and 6.8:1 on every dark one; icons need
3:1.

> [!decision] failed_robot = robot Also add the matching rule for
> `data-bob-agent-pip="cross"`: set the ink to
> `var(--bob-task-link-agent-failed-color, var(--text-error))`. Give its robot the same
> 3:1 preview check and CSS assertion, and update the `failed` row of the docs table.

> [!decision] failed_robot = badge Leave every rule for `cross` as it is.

## Governing decisions

- `decisions:agent-walk-counts-waiting-tasks` makes green the color for finished runs,
  and it counts `review` and `review_thin` as one group. That is why both get the green
  robot.
- `decisions:review-is-read-from-the-agent` puts these tasks in the REVIEW lane. This
  plan only paints a state that Bob already reads. It stores nothing, and it does not
  change which tasks are in the lane.

No memory note becomes false, so none changes.

## Steps

### 1. Paint the robot (`bob-plugins`, `plugins/bob-ledger-tools/styles.css`)

Open the repo with `/sase_repo`. All of this goes in the "Task-link agent marks" block.
No JavaScript changes: the host already carries `data-bob-agent-pip="check"` for exactly
the two finished states.

1. On `body`, add a finished ink next to `--bob-task-link-agent-ink`:
   - `--bob-task-link-agent-review-l: 0.58`, and `0.8` under `body.theme-dark`
   - `--bob-task-link-agent-review-ink`, first as
     `color-mix(in srgb, var(--color-green, #08b94e) 60%, var(--text-normal))`
   - then, inside `@supports (color: oklch(from red l c h))`, as
     `oklch(from var(--color-green, #08b94e) var(--bob-task-link-agent-review-l) min(c, 0.18) h)`.
     The Agents footer uses the same two-step pattern.
2. Add one rule that re-inks the whole mark:

   ```css
   .bob-task-link-agent[data-bob-agent-pip="check"] {
     --bob-task-link-agent-ink: var(
       --bob-task-link-agent-review-color,
       var(--bob-task-link-agent-review-ink)
     );
   }
   ```

   The robot, its `✓`, and the hover halo all read this ink, so they change together.
   The existing `--bob-task-link-agent-review-color` theme hook still wins, and the
   `thin` rule still paints that badge amber.

3. Update the block's comment: robot color says finished, badge color says how it went.

Do not touch the masks, box, capsule, forced-colors rules, or task-line agent chips. The
chips already say `✓ Review` in words.

### 2. Prove it

- **`scripts/test-ledger-tools-task-link-agent-marks.cjs`:** assert the new ink, its
  `@supports` upgrade, the dark lightness, and the `check` rule. Assert that no other
  pip re-inks the robot (except `cross` if `failed_robot` is `robot`), and that `thin`
  still has its warning badge.
- **`scripts/preview-task-link-agent-marks.{cjs,template.html}`:** add a section with
  finished, finished-with-a-warning, working, and failed marks side by side on every
  open lane color, and raise `MARKS` to match. Extend `measure()` to read the painted
  robot and badge colors, and fail the run when any of these is false:
  - every finished robot has at least 3:1 contrast against what is behind it
  - both finished states share one robot ink, and it differs from the working ink
  - the `review` badge matches its robot, and the `thin` badge does not
- **`scripts/obsidian-task-link-agent-marks-e2e.cjs`:** add the robot's computed color
  to `MARKS_PROBE`, and record one check on the pips note that the two finished robots
  match each other and differ from the working one.

Run the preview with `--out` under `$TMPDIR`, then look at the light, dark, and
forced-colors screenshots. Apollo has no Obsidian, so only the e2e script's offline
self-test runs there. If the full e2e is not run elsewhere, say so in the bead's close
note.

### 3. Update the docs

- **`bob-plugins` `docs/agent-chips.md`:** in "Task link agent marks", update the
  Principles (a green robot means the agent has finished), the tint column for `review`
  and `review_thin`, and the robot-ink and hover sentences under "Glyph and host".
- **`bob-plugins` `docs/bob-ledger-tools.md`:** say in the feature bullet that the robot
  turns green when the agent finishes.
- **`bob-cli` `docs/agents.md`:** add the same sentence to the paragraph on the robot
  mark after a task link.

### 4. Ship it

1. Bump `bob-ledger-tools` one minor version from whatever is current, then run
   `npm run docs:gen`.
2. In `bob-plugins`, run `npm ci`, `npm run validate`, `npm test`, and
   `npm run docs:check`. In `bob-cli`, run `just docs-check` and `sase tool run check`.
3. Land both repos, then run `bob plugins sync`. If it refuses, follow "When sync
   refuses an overwrite" in `docs/develop/deployment.md`, and never pass `-F`.
4. Bryan reads these notes on the MacBook, and plugin files do not travel with vault git
   sync. Deploy there too with the documented `ssh mac 'bob plugins sync'`. If the Mac
   is asleep or refuses, leave it and put that command in the return's check line.
5. Record `sase bead return bob-cli-17t` with the landed `bob-plugins` commit, then run
   `sase bead close bob-cli-17t --note "<what was verified>"`.

## Done when

- On the daily note from the screenshot, the two finished agents have green robots and
  the working ones stay grey, in both light and dark mode.
- The preview's contrast checks pass on every row color.
- Tests and docs checks pass in both repos, and the plugin is deployed.
