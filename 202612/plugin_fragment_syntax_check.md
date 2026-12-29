---
tier: tale
title: Check bob-plugins fragment syntax in one Node process
goal:
  The bob-plugins build:check finishes in a few seconds instead of over a minute, and
  still names the fragment and line that does not parse.
size: small
proposed_by: bbugyi200.apollo.bob-cli-1ak--review
proposed_with: codex/gpt-6.3-astra
bead: bob-cli-1ak
create_time: 2026-12-29 17:08:22
status: wip
---

- **BEAD:**
  [bob-cli-1ak](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1ak/README.md)

# Plan: Check bob-plugins fragment syntax in one Node process

Work for task bead `bob-cli-1ak`, which delivers feature bead `bob-cli-17a`.

## Problem

In the linked `bob-plugins` repo, `syntaxCheck` in `scripts/build-plugins.mjs` starts a
new `node --check` process for every fragment and every assembled bundle, one after
another. That is about 1,675 processes today. `npm run build`, `npm run build:check`,
`npm run validate`, and `npm test` all pay for it.

Measured on apollo at bob-plugins `ce76d03b`, load about 11:

| Builder                                   | `--check` over the real tree |
| ----------------------------------------- | ---------------------------- |
| Today, one process per fragment           | 99.3 s                       |
| Scratch prototype of this plan, 1 process | 2.25 s                       |

## Goal

`build:check` finishes in a few seconds, accepts and rejects the same plugins as today,
and still names the fragment, the line, and the source text when something does not
parse.

## Approach

Compile in-process with `compileFunction` from `node:vm`, passing the five CommonJS
wrapper parameters (`exports`, `require`, `module`, `__filename`, `__dirname`). It
compiles without running the code.

Do not use `vm.Script`, although the bead suggests it. A script is not a CommonJS module
body: it rejects a top-level `return` that Node accepts, and it accepts
`const require = 1`, which breaks when the plugin loads. `compileFunction` got both
right in a side-by-side probe of 26 inputs.

## Changes, all in `bob-plugins`

Open the repo with `/sase_repo` and read its `AGENTS.md` first.

### `scripts/build-plugins.mjs`

- Replace the `execFileSync` import with `compileFunction` from `node:vm`.
- Rewrite `syntaxCheck(source, label, filename)` to call
  `compileFunction(source, <the five parameters>, { filename })`. On failure, throw the
  same `<label> does not parse under Node: <detail>` error, with the first five lines of
  `error.stack` as the detail. Node puts `file:line`, the source line, the caret, and
  the message there, as `node --check` prints them.
- Keep passing the fragment's absolute path as `filename`.
- For the assembled bundle, pass `bundle.toString("utf8")` and the filename
  `assembled main.js`. The error then reads `assembled main.js:5` where it now reads
  `[stdin]:5`. Do not use the path of the real `main.js`: the text being checked has not
  been written there, so the line could be wrong for the file on disk.
- Add a short comment saying why the parameters are there and that the check stays
  in-process because there are over 1,600 fragments.

The order of checks, the error collection across plugins, and the bundle bytes do not
change.

### `scripts/test-plugin-build.cjs`

Use the existing `fixture` and `quiet` helpers.

- Extend the fragment syntax test: a multi-line fragment with the mistake on line 3 must
  report `src/bad.js`, `bad.js:3`, and the source line, and write no output.
- Add a test that two fragments declaring the same `const` fail as
  `assembled main.js does not parse under Node` with `already been declared`, and write
  no output. Nothing covers the assembled check today.
- Add a CommonJS scope test: a fragment with a top-level `return` builds, and one with
  `const require = 1` is rejected by fragment name.
- Add a regression test that neither build nor `--check` starts a child process or runs
  plugin code. Put a top-level `throw new Error("plugin executed");` in a valid
  two-fragment fixture. Replace the `node:child_process` launch functions with counters
  and call `syncBuiltinESMExports()` from `node:module` so the builder's ES import sees
  them. Build the fixture, then run `buildPlugins(repo.root, { check: true })` against
  that output. Both calls must succeed with zero launches. Restore the functions and
  sync again in a `finally`. For one build the prototype probe counted 3 launches with
  today's builder and 0 with the new one.

## One intended difference

In the apollo probes, a static `import`, an `export`, top-level `await`, or a top-level
`const require` declaration passed the per-fragment check and then failed the assembled
check with a misleading warning about ES modules. The new check rejects these at the
fragment, by name. The plugin fails either way. Dynamic `import()` remains valid.

## Out of scope

- `scripts/validate-manifests.mjs` also uses `node --check`, but once per plugin: 15
  processes, 1.7 s for the whole script. Its documentation stays correct.
- An option to build one plugin. A full build in about 2 s removes the need.
- Docs. `docs/develop/architecture.md` says the build checks each fragment and the
  assembled bundle, which stays true.

No plugin source, generated `main.js`, or manifest version changes. No recorded decision
governs this build tooling.

## Verification

1. Run `npm ci` after checkout or a lockfile change, even if `node_modules` exists.
2. `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-plugin-build.cjs`
   passes. Also confirm that the child-process test fails against the old `syntaxCheck`.
3. `time npm run build:check` passes on the real tree in a few seconds. Record the time.
4. `npm run build` reports every plugin as `unchanged`, and `git status` shows only the
   two script files.
5. Temporarily break line 3 or later of one real fragment, confirm that
   `npm run build:check` names that fragment and line, then restore it.
6. `npm run validate` passes.
7. `npm test` passes. Run it through `/sase_monitor` if it may outlast the turn. If a
   load-sensitive performance test fails, rerun that file alone before judging it.
8. Run `bob plugins sync`, as the repo's `AGENTS.md` requires after any change. No
   plugin content changed, so it should have nothing of ours to deploy. If it refuses to
   overwrite another checkout's deploy, follow `AGENTS.md` and never pass `-F`.

## Closing the bead

After verification, record the return on `bob-cli-1ak` with outcome `done`, giving the
before and after `build:check` times and telling Bryan to check with
`time npm run build:check` in bob-plugins. Use the commit SHA as evidence if it exists
by then, otherwise `-n` with the reason. Then close `bob-cli-1ak` with a note of what
was verified. Do not close `bob-cli-17a`; SASE closes it from the return.
