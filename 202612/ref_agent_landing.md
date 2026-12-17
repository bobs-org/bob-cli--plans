---
tier: tale
title: Fix Ref Card narrow elision and chezmoi hook verification, then land bob-cli-10k
goal:
  Complete the two remaining bob-cli-10k epic gaps (Ref Card narrow middle elision in
  bob-plugins and capture hook probe, validation, and bashunit tests in chezmoi) and
  close out epic bob-cli-10k cleanly.
size: small
proposed_by: bbugyi200.apollo.bob-cli-10k.land
proposed_with: agy/gemini-4-neon-xhigh
bead: bob-cli-10k
status: done
---

- **PARENT:**
  [202612/ref_agent_sidecar_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)
- **BEAD:**
  [bob-cli-10k](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10k/README.md)
- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.land.md)
- **COMMITS:**
  - [3301232](https://github.com/bbugyi200/dotfiles/commit/330123250fc8393ab35eb84a2a7df89c260b9a8d)
    — fix(bob-research-capture): tighten help probe, URL validation, and bashunit tests

# Finish Ref Card narrow middle elision and capture hook verification for bob-cli-10k

Land-agent verification of `bob-cli-10k` (`plan:202612/ref_agent_sidecar_links.md`)
confirmed all 8 phases landed across `bob-cli`, `sase`, `bob-plugins`, `chezmoi`, and
`bob-mac-capture`, with `scripts/dev/ref_agent_acceptance --with-checkouts` passing 5/5
and all 6 `PROPOSED FOLLOW-UP:` notes already triaged (recorded on `bob-cli-10k`). Two
epic-caused implementation and test gaps remain before `bob-cli-10k` can close:

1. **`bob-plugins` (`bob-cli-10k.4`)**: Ref Card narrow-width middle elision is broken.
   `plugins/bob-ledger-tools/src/249r-plugin-ref-note-card-dom.js` renders one text node
   `${part.name} ↗` inside `<a class="bob-ref-card-byline-agent">`
   (`display: inline-flex`), and `styles.css` places
   `overflow: hidden; text-overflow: ellipsis; white-space: nowrap` directly on that
   flex container. Per CSS Overflow, `text-overflow: ellipsis` does not apply to flex
   containers and single-span truncation clips the end instead of middle-eliding to
   retain `.final ↗` at `max-width: 420px`. Also, `.bob-ref-card-byline-agent:hover`
   applies link hover styling to the non-interactive name-only `<span>`.
2. **`chezmoi` (`bob-cli-10k.6`)**: The capture adapter help probe, URL validation, and
   bashunit test coverage do not meet `plan:202612/ref_agent_sidecar_links.md` §6:
   - `home/bin/executable_bob_research_capture` checks only substring
     `"-g" in help_text and "-u" in help_text` without checking
     `help_result.returncode == 0` or requiring both short and long option spellings
     (`-g`/`--agent` and `-u`/`--agent-url`) at token boundaries.
   - `producer_metadata()` uses `.strip()` instead of `.strip(" ")`, and
     `valid_agent_url()` misses DEL (`\x7f`), C1 controls (`0x80–0x9f`), bidi controls
     (`\u061c`, `\u200e`, `\u200f`), and raw-authority `@` checks enforced by
     `bob-cli/src/native/agent_producer.rs`.
   - `tests/bash/bob_research_capture_test.sh` added only one direct-pair test; it lacks
     stub `sase` coverage, linker-to-lead substitution, lookup-count and `--cwd` (with
     spaces) assertions, overwrite/reread attribution, missing-sibling and all `sase`
     fallback cases, old-binary/failed-help probes, and single-create failure exit
     propagation.

## Governing decisions

- `decisions:cabinets-absorb-catalogs-at-render-time` and
  `decisions:snapshots-top-the-cabinet-stack`: keep Ref Card byline changes strictly
  inside the byline DOM/CSS without altering identifiers, reading-task embeds, or
  cabinet keys.
- `decisions:references-are-ingested-at-birth`: keep `bob_research_capture` invoking
  `bob ref create` exactly once per capture with no partial-create retry.
- `decisions:bob-cli-releases-ride-a-daily-train`: never edit `Cargo.toml` versions or
  `CHANGELOG.md`.
- Epic `bob-cli-10k` reviewer decisions remain final (`capture_cli = lower_strict`,
  `pdf_credit = pill`, `mac_refs = yes`, `history = prospective`,
  `delegation = separate`).

## 1. Fix Ref Card narrow middle elision in `bob-plugins`

Open `bob-plugins` via `sase repo open bob-plugins -r "..."` and read its `AGENTS.md`
first.

1. In `plugins/bob-ledger-tools/src/249r-plugin-ref-note-card-dom.js`:
   - Add a small helper that splits `part.name` into `{ head, tail }` for middle
     elision: for dotted names with a non-empty prefix and suffix
     (`lastDot > 0 && lastDot < name.length - 1`, e.g. `research.9n.final`), split at
     the last `.` (`head = "research.9n"`, `tail = ".final"`); for undotted names longer
     than 10 characters, split the last 6 characters as `tail`; otherwise keep
     `head = part.name`, `tail = ""`.
   - Inside `refNoteCardAgentLink` and `refNoteCardAgentText`, keep the leading
     `.bob-ref-card-byline-agent-glyph` span, then wrap the text in a
     `<span class="bob-ref-card-byline-agent-label">` containing:
     - `<span class="bob-ref-card-byline-agent-head">` with `head`
     - `<span class="bob-ref-card-byline-agent-tail">` with `${tail} ↗` for links (or
       `tail` when non-empty for name-only spans).
   - Keep `link.textContent === "${part.name} ↗"`, `span.textContent === part.name`,
     `aria-label="Open SASE agent <name> on <host>"`, and `title` unchanged so
     accessible names, tooltips, and existing assertions stay exact.
2. In `plugins/bob-ledger-tools/styles.css`:
   - Scope hover and focus-visible link underline/outline styling to
     `a.bob-ref-card-byline-agent` so `.bob-ref-card-byline-agent--text` stays muted and
     non-interactive on hover.
   - Keep `.bob-ref-card-byline-agent-label` as normal inline text above 420px (with
     `min-inline-size: 0;`) so wide cards wrap naturally and
     `.bob-ref-card-byline-agent`'s `gap: 0.25em` sits only between the glyph and label.
   - Inside `@container bob-property-card (max-width: 420px)`:
     - Keep `.bob-ref-card-byline-agent` as `min-inline-size: 0; max-inline-size: 100%;`
       (do not put `text-overflow: ellipsis` on the flex container).
     - Set `.bob-ref-card-byline-agent-label` to
       `display: inline-flex; align-items: baseline; flex: 0 1 auto; min-inline-size: 0; max-inline-size: 100%;`.
     - Set `.bob-ref-card-byline-agent-head` to
       `display: block; flex: 0 1 auto; min-inline-size: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;`.
     - Set `.bob-ref-card-byline-agent-tail` to `flex: none; white-space: nowrap;`.
3. In `scripts/test-ledger-tools-ref-note-card-kit.cjs`:
   - Add assertions verifying that a linked dotted agent (`research.9n.final`) renders
     `.bob-ref-card-byline-agent-head` (`research.9n`) and
     `.bob-ref-card-byline-agent-tail` (`.final ↗`), a long undotted agent splits its
     tail, a name-only span omits `↗`, and `styles.css` applies
     `text-overflow: ellipsis` on `.bob-ref-card-byline-agent-head` inside the
     `max-width: 420px` container query while keeping `.bob-ref-card-byline-agent-tail`
     non-shrinking and hover scoped to `a.bob-ref-card-byline-agent`.
4. Run `npm run build`, `npm run build:check`,
   `node --test scripts/test-ledger-tools-ref-note-card-kit.cjs`, and
   `npm run docs:check` in `bob-plugins`. Sync the updated bundle to the vault from
   inside the opened `bob-plugins` checkout with `bob plugins sync --no-pull` (following
   the overwrite-protection rules in `bob-plugins/AGENTS.md` if refused).

## 2. Tighten capture hook probe, validation, and bashunit suite in `chezmoi`

Open `chezmoi` via `sase repo open chezmoi -r "..."` and read its `AGENTS.md` first.

1. In `home/bin/executable_bob_research_capture`:
   - In `producer_metadata()`, trim only ASCII spaces (`.strip(" ")`) instead of
     `.strip()` so leading/trailing tabs or newlines are rejected rather than silently
     normalized, and remove `.strip()` inside `valid_agent()` so it validates the
     space-trimmed value strictly.
   - In `valid_agent_url(value)`, reject DEL (`0x7f`), C1 controls
     (`0x80 <= ord(c) <= 0x9f`), bidi controls `\u061c`, `\u200e`, `\u200f` (in addition
     to `\u202a–\u202e` and `\u2066–\u2069`), and any `@` in `parsed.netloc`, matching
     `bob-cli/src/native/agent_producer.rs`.
   - For the linker sibling check (`research.<id>.linker`), accept either
     `<target-stem>__final.md` (`Path(target).stem + "__final.md"`) or
     `<stable-stem>__final.md` in `Path(target).parent`.
   - In `create_with_metadata()`, require `help_result.returncode == 0` and
     token-bounded presence of BOTH short and long option spellings (`-g` and `--agent`,
     `-u` and `--agent-url`) in `bob ref create --help` output before forwarding
     `-g`/`-u`.
2. In `tests/bash/bob_research_capture_test.sh`:
   - Update `write_fake_bob`'s `--help` fixture to emit realistic clap spellings
     (`-g, --agent <NAME>` and `-u, --agent-url <URL>`).
   - Add a configurable stub `sase` command in `FAKE_BIN` recording call count and argv.
   - Add tests covering every §6 requirement:
     - Linker (`research.9n.linker`) + sibling `__final.md` substitutes
       `research.9n.final` and the resolved HTTPS URL with exactly 1 `sase agent url`
       lookup and `--cwd <target-parent>`, including paths with spaces.
     - Direct `research.9n.final`, `solo.1`, and `research.9n.linker` without a sibling
       `__final.md` perform 0 `sase` lookups and keep their incoming pair.
     - Every `sase` fallback case keeps the original linker pair without URL surgery:
       nonzero exit, missing `sase` executable, timeout (>3s), non-HTTPS `http://` URL,
       multi-line output, and malformed URL (spaces/bidi/bad `%` escape).
     - Invalid env inputs (control/DEL/bidi chars, leading newline, URL without agent)
       are discarded safely without blocking capture.
     - Attribution forwarding works across first capture (`-f`), overwrite
       (`-f=overwrite`), and reread (`-f`).
     - Old or broken `bob` binaries (missing flags, short flags only without
       `--agent`/`--agent-url`, prose containing `-g`/`-u`, nonzero `--help` exit, or
       `--help` timeout) omit `-g`/`-u` and still invoke `bob ref create` once.
     - A failing `bob ref create` with attribution runs exactly once (no retry) and
       propagates its real exit code.
3. Run `bashunit tests/bash/bob_research_capture_test.sh` and
   `just test-bash </dev/null` in `chezmoi`, and ensure no stray `.bashunit/` artifact
   remains in `git status`.

## 3. Integrated verification across checkouts

Open `sase` via `sase repo open sase -r "Verify full-checkout acceptance suite"`
(alongside the already-opened `bob-plugins` and `chezmoi` checkouts), then from the
`bob-cli` workspace root run:

- `bash scripts/dev/ref_agent_acceptance --with-checkouts` (confirming 5 passed, 0
  skipped against the updated `bob-plugins` and `chezmoi` checkouts).

## 4. Close out epic `bob-cli-10k`

`bob-cli-10k` has no `parent_bead` and all 6 child `PROPOSED FOLLOW-UP:` notes are
already triaged (see `bob-cli-10k` note #1). Close the epic in the same turn as this
work (do not wait on a commit SHA, push, or CI run):

1. Run `sase bead epic-symbols bob-cli-10k` and confirm no entries remain (resolve or
   re-key any entry if present; never use `--force` to make close succeed).
2. Close the epic:
   `sase bead close bob-cli-10k --note "<concise summary of verified phases 1-8, Ref Card narrow middle-elision fix, chezmoi probe/validation/bashunit completion, --with-checkouts 5/5 pass, and triaged follow-ups bob-cli-10m/10n/10o/10p + bob-cli-10f + bob-cli-109>"`.
3. Run `just symvision` if the recipe exists in the repo (confirm whitelist clean; skip
   only if `bob-cli`'s `justfile` has no `symvision` recipe).
4. Open the `plans` sidecar with `sase repo open plans -r "Mark bob-cli-10k plan done"`
   and set `status: done` in the frontmatter of `202612/ref_agent_sidecar_links.md`
   under the returned path.
5. Finish the turn through `/sase_final`, committing every modified repo (`bob-plugins`,
   `chezmoi`, `plans`, and `bob-cli` if touched). Note in the final response that
   `chezmoi update -a --force` should run after the `chezmoi` commit lands on
   `origin/master`.
