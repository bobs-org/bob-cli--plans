---
tier: tale
size: small
title: Tell agents where bob can be compiled, and how much memory it needs
goal:
  Before compiling bob_cli, agents know to avoid the 8 GB MacBook, where to build
  instead, and why we recommend a machine with at least 16 GB of RAM.
research:
  - ref: research:202612/mac_install_compile_time/mac_install_compile_time.md
    why:
      Documents swapping on the MacBook and why the compiler settings tested left too
      little room for other processes
decisions:
  build_memory_note:
    ask:
      Add compiling_bob.md to steer builds off the 8 GB MacBook and recommend at least
      16 GB of RAM?
    memory:
      - compiling_bob.md
    default: false
    answer: true
proposed_by: bbugyi200.apollo.bob-cli-1ba--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1ba
decided_by: reviewer
decided_via: tui
create_time: 2026-12-30 20:39:13
status: wip
---

- **BEAD:**
  [bob-cli-1ba](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ba/README.md)

# Tell agents where bob can be compiled, and how much memory it needs

> [!important] Enable `build_memory_note` at approval to add the note The request came
> from bead `bob-cli-1ba`, so the memory decision defaults to off. Leaving it off means
> no repository changes.

## Is "at least 8 GB" true?

**8 GB is too little for reliable local builds.** GitHub's 7 GB macOS runners do finish
builds (`docs/develop/ci.md`), so these measurements do not establish a hard minimum. We
recommend at least 16 GB of RAM for one heavy compile at a time.

| Compile of `bob_cli`    | Largest `rustc`  | Whole machine    |
| ----------------------- | ---------------- | ---------------- |
| `bob` itself, or Clippy | 8.5 to 9.1 GiB   | 9.7 to 10.3 GiB  |
| The library's own tests | 12.2 to 12.7 GiB | 13.0 to 13.3 GiB |

These are the peaks that Linux CI logged for commits `525aa8ab5`, `13d76bf76` and
`e013df267` on 2026-12-30 (`ci.yml` runs 52833865560, 52852762609 and 52861932055). CI
turns debug information off. A local debug build of `bob` on apollo reached 9.8 GiB the
same evening. We have no local measurement for the test build.

- **The MacBook has 8 GB** (`hypnos`, checked with `sysctl hw.memsize`), so it swaps.
  Three installs there on 2026-12-21 took 21, 38 and 43 minutes. On 2026-12-30 an
  agent's two builds were cut off after 30 and 20 minutes, unfinished (`bead:sase-29c`).
- **Concurrent builds can exceed 16 GB.** The two compiler peaks add up to about 22 GiB.
  CI separates them. Even the test build alone left little room on the runner.
- **Changing compiler settings left little room for macOS.** The full builds in the Mac
  install study still peaked above 8 GiB under every profile tested.

## Where it belongs

In a new reference note, with the rule itself in its one-line description.

- Every agent in this repo sees that description without opening the note, and so does
  an agent from another project that follows the `sase repo open` prompt to read this
  repo's rules. An agent has to know this before it types `cargo build`.
- The figures and the ways around the problem load only when needed. As a core note, all
  of it would cost every agent context on every turn. SASE also cannot yet approve a
  core note edit through a plan (noted on `sase-1hi`), so `gotchas.md` was not an
  option.
- `decisions:mac-bob-comes-from-ci-builds` covers Mac installs. Link to it and leave the
  accepted record intact. The new note also covers agents' own builds and checks.

A note cannot stop an agent that never reads it. The hard stop is a build guard on the
Mac, already filed as `sase-29g`. It is not part of this plan.

## The memory note

> [!decision] build_memory_note Use `/sase_memory_write` to create
> `sase/memory/compiling_bob.md` with the text below.
>
> ```markdown
> ---
> type: reference
> parent: AGENTS.md
> description: >-
>   Read before building or checking `bob_cli`. Do not compile on the 8 GB MacBook
>   (`hypnos`), even over SSH. Use the installed `bob` or build on athena or apollo (16
>   GB or more recommended).
> ---
>
> # Compiling Bob
>
> On `hypnos`, use the installed `bob` unless Bryan explicitly asks to compile there.
> The 8 GB MacBook can swap heavily and builds can time out. Run `cargo build`,
> `cargo test`, `cargo clippy` and `sase tool run check` on athena or apollo.
>
> Plan for at least 16 GB of RAM. On a 16 GB machine, run one heavy compile at a time.
> In Linux CI, a single `rustc` peaked around 9 GiB for `bob` or Clippy and 13 GiB for
> the library tests. One process can exceed 8 GB even with `-j1`.
>
> On the Mac, `just install` and `just install-all` normally download a CI build. They
> can compile locally if build inputs have local changes or no CI build covers the
> checkout. See [[decisions/mac-bob-comes-from-ci-builds]].
> ```
>
> Then run `sase memory init -C` to regenerate `AGENTS.md`, `CLAUDE.md` and the memory
> README. `-C` leaves the commit to the normal end-of-turn flow. Never edit the
> generated files by hand.
>
> The regeneration also refreshes `sase/artifact_relations.json` and
> `sase/memory/sase_beads.md`, which were already out of date before this work. Keep
> those generated updates. If anything else unrelated changes, stop and find out why.

> [!decision] build_memory_note = no Make no repository changes. Skip regeneration,
> verification and the success return below. If Bryan left the decision off, record a
> `declined` return for `bob-cli-1ba` explaining that the note was declined, then close
> the bead. If no human reviewed the decision, follow the declined-change procedure in
> `/sase_memory_write` instead. Use `/sase_var` to record `NO_COMMIT_REASON` if the host
> expects a commit.

## Verify and finish if the note was approved

- Run `sase memory init --check`. Expect no project changes pending. A warning about a
  home memory file is expected.
- Check that the description appears once in each of `AGENTS.md` and `CLAUDE.md` and
  gives the Mac warning, the alternatives and the RAM recommendation on its own.
- Run
  `sase memory read compiling_bob.md -r "Verify build guidance and Mac decision link"`
  and check that the link resolves. No compilation is needed.

After verification, record the return and close the bead.

```bash
sase bead return bob-cli-1ba -o done \
  -s 'Bob memory steers builds off the 8 GB MacBook and recommends at least 16 GB of RAM.' \
  -v 'Run sase memory read compiling_bob.md -r "Check build guidance" in bob-cli. Check for the Mac warning, suggested hosts and 16 GB recommendation.' \
  -e research:202612/mac_install_compile_time/mac_install_compile_time.md
sase bead close bob-cli-1ba --note "<what you verified>"
```

If the change already has a commit by then, pass that SHA to `-e` instead.
