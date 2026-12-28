# eluvix.com Website — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/eluvix.com`](https://github.com/Eluvixos/eluvix.com).

## Scope

Public Eluvix website (`Eluvixos/eluvix.com`) in the Techno-Grimoire Codex aesthetic.

## What Is Worth Building

- Preserve the Techno-Grimoire Codex design tokens, self-hosted fonts, and clean obsidian header.
- Keep MDX escaping valid (no unescaped JSX-like brackets or raw mustache braces outside backticks/code fences).
- Keep ephemeral `.impeccable/{build,mocks,questions,review}/` artifacts gitignored.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
