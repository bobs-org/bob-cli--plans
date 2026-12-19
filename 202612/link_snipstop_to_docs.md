---
tier: tale
title: Link Snipstop’s README to the three integration docs
goal:
  Readers can reach the sase-macro-lsp, Bob Mac Capture, and SASE snippet documentation
  from Snipstop’s opening sentence.
size: small
proposed_by: bbugyi200.athena.1oi
proposed_with: codex/gpt-6.3-astra
create_time: 2026-12-19 08:03:03
status: wip
---

# Link Snipstop’s opening sentence to all three integrations

The task `sase.md#^link-snipstop-to-docs` and its annotated screenshot mark the first
sentence under `# snipstop` on GitHub. Readers should be able to open each integration’s
documentation directly from that sentence.

## Change

Use `/sase_repo` and run
`sase repo open snipstop -r "Link the three integration docs in Snipstop's README"`.
Work in the returned `bbugyi200/snipstop` checkout. Change only the opening paragraph of
its root `README.md`, keeping the terminal as plain text and placing SASE in the third
marked position.

```markdown
One composable snippet engine for the terminal,
[Neovim](https://sase.sh/reference/integrations/editor/#language-server "sase-macro-lsp"),
[Bob Mac Capture](https://bobs-org.github.io/reference/mac-capture/capture-panel/#snippets),
and [SASE](https://sase.sh/reference/tui/snippets/#snippets-1).
```

The link title identifies the language server while keeping the screenshot’s Neovim
label. The editor reference explains how `sase lsp` starts `sase-macro-lsp`. Bob’s
Snippets section covers the Capture export and picker. The final link goes straight to
the Snipstop catalog in the SASE prompt composer. The explicit `#snippets-1` skips the
page title and Macro Browser.

Keep the diagram, local integration guide, Docs list and remaining README unchanged.
Leave the vault and all other repositories untouched. The Bob decision review
(`decisions:decision-rules-are-read-at-planning-time`) found no change to the client
boundary in `decisions:mac-capture-is-a-thin-client`.

## Verify in Snipstop

1. Render the first paragraph with `pandoc --from=gfm --to=html` or a GitHub Markdown
   preview. Check one sentence with three working links in the order above, punctuation
   outside the links, and no visible Markdown syntax.
2. Open each link in a browser or fetch the HTML with a browser user agent. Verify a
   successful response and the actual destination heading and content for each fragment.
   All three returned HTTP 200 with matching heading IDs during planning. Snipstop’s
   `just docs-check` skips external URLs.
3. Run `just docs-check` and `git diff --check`. Review `git diff -- README.md` and
   `git status --short` to confirm only the intended paragraph changed.
