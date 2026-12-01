---
tier: tale
title: Fix the Bob Mac Capture build broken by an untyped flatMap closure
goal:
  bob-mac-capture compiles again on macOS (CI and `just install`), so the
  registered-PATH change from 759689b ships unchanged.
size: small
proposed_by: bbugyi200.athena.1il
proposed_with: claude/opus
create_time: 2026-12-01 13:56:19
status: wip
---

# Plan: Fix the Bob Mac Capture build broken by `systemPathEntries`' untyped `flatMap` closure

## Problem

`just install` for `bob-mac-capture` (run on the Mac by bob-cli's `just install-all`)
fails while building `CaptureCore`:

```
Sources/CaptureCore/BobEnvironment.swift:86:24: error: cannot convert value of type '[Any]' to closure result type 'String'
```

The `FileManager` / `Sendable` lines in the same output
(`BobExecutableResolver.swift:4`, `CanceledDraftStashStore.swift:46`) are **old
warnings, not errors**. They are unrelated and out of scope.

## Root cause (confirmed)

bob-mac-capture commit `759689b` ("fix(mac-capture): include macOS registered PATH
entries") added `BobEnvironmentBuilder.systemPathEntries(etcDirectory:fileManager:)` in
`Sources/CaptureCore/BobEnvironment.swift`. It ends with:

```swift
return ([pathsFile] + pathFiles).flatMap { file in
    guard let contents = try? String(contentsOf: file, encoding: .utf8) else {
        return []
    }
    return contents
        .components(separatedBy: .newlines)
        ...
}
```

The closure has several statements and no declared return type. `Sequence.flatMap` is
overloaded: one version returns the segments of a sequence, and a deprecated version
does the job of `compactMap` (it returns an optional). The early `return []` is an empty
array literal, and nothing tells the compiler its element type. The only context comes
from the outer `-> [String]` return, and that isn't enough to choose an overload and its
generic `SegmentOfResult`. The compiler falls back to `[Any]` and fails, so
`CaptureCore`, and everything that depends on it, does not compile.

This was reproduced independently in three places:

- **Mac Command Line Tools** (Bryan's `just install`):
  `cannot convert value of type '[Any]' to closure result type 'String'` at 86:24.
- **GitHub Actions** (`macOS 26 SwiftPM`, master CI run `46716915014` on `759689b`):
  same error. The **Build** step is red, so Test, Bundle, and the install gates were
  skipped.
- **athena, Linux Swift 6.0.3** (`swift build --target CaptureCore` on a scratch copy):
  `cannot convert return expression of type 'Array<Array<Any>.Element>' to return type 'Array<String>'`
  at 84:42.

How it escaped: the commit was pushed without compiling. It has no `ci/precommit/*`
snapshot run, even though `just portable-check` on athena reproduces the failure.
`AGENTS.md` already forbids that ("Never land Swift you have not compiled"), so no
process change is planned.

Governing decision: `decisions:mac-capture-is-a-thin-client`. Building the subprocess
environment is part of the app's own process orchestration. This fix keeps that behavior
exactly as `759689b` intended (fixed PATH, then `/etc/paths`, then `/etc/paths.d`). It
moves no grammar, preview, or vault logic into Swift.

## Fix

Give the closure an explicit result type so the empty literal and the overload are both
fixed to `[String]`. This is a one-line change in
`Sources/CaptureCore/BobEnvironment.swift` (currently line 84):

```swift
return ([pathsFile] + pathFiles).flatMap { file -> [String] in
```

Leave everything else alone: function body, behavior, tests, and docs.

**Pre-verified on a scratch copy on athena**, so this is not a guess:

- `swift build --target CaptureCore` succeeds with 0 errors.
- `swift test --filter BobEnvironmentTests` passes all 6 tests, including the 3 that
  `759689b` added (`testAppendsSystemPathEntriesAfterTheFixedPathWithoutDuplicates`,
  `testReadsSystemPathFilesInOrderAndDropsBlankAndRelativeEntries`,
  `testMissingSystemPathDirectoryReturnsNoEntries`).
- `swift format lint` on the file reports only warnings and exits 0, the same as the
  green CI lint step. The repo carries thousands of existing format warnings. Following
  `AGENTS.md`, format only the line you change and do not re-indent the rest of
  `systemPathEntries`.

## Steps

1. Open the linked repo with your `/sase_repo` skill
   (`sase repo open bob-mac-capture -r "<reason>"`). Read its `AGENTS.md`, and work only
   in the path that command prints. Confirm `origin/master` still has `759689b` (or a
   later commit) and that the closure still lacks a return type. If someone already
   fixed it, stop and report that instead.
2. Make the one-line edit above.
3. Compile and test on athena, which has Swift:
   - `just portable-check`, the full gate from `AGENTS.md`. It parse-lints every Swift
     file, then runs `swift build --build-tests` and `swift test` for the portable
     targets. It is slow, so run it through your `/sase_monitor` skill or with a large
     foreground timeout. Do not skip it.
   - A Mac scratch compile is **not** required. The change touches only `CaptureCore`,
     which `portable-check` compiles, and no `Sources/BobMacCapture*` or
     `Tests/BobMacCapture*` file. Never run `just install` or use Bryan's checkout on
     the Mac.
4. Run `Scripts/macos-ci-check` from the opened repo before landing (required by
   `AGENTS.md`). It pushes a throwaway `ci/precommit/*` snapshot and waits for the
   exact-SHA macOS workflow, which takes about 30 minutes, so run it through
   `/sase_monitor`. It must exit 0, with Build, Test, Bundle, and the install gates all
   green. If it fails, read the failing step's log and fix the cause. Do not land a red
   snapshot.
5. Land it as one commit, for example
   `fix(mac-capture): type systemPathEntries flatMap closure for macOS builds`. After
   the push, watch the exact-SHA master CI run to green with `/sase_monitor`, as
   `AGENTS.md` requires.
6. In the final report, tell Bryan to rerun `just install-all` (or `just install` in
   bob-mac-capture) on the Mac to pick up the fixed commit.

## Out of scope

- The old `FileManager` `Sendable` warnings in `BobExecutableResolver` and
  `FileCanceledDraftStashStore`.
- Reformatting `systemPathEntries` beyond the changed line.
- Any bob-cli change. bob-cli's `d96ba06a` ("fix(refs): explain off-PATH xelatex") is
  related context only.
