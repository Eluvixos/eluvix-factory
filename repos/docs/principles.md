# EluvixOS Documentation — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/docs`](https://github.com/Eluvixos/docs).

## Scope

Shared EluvixOS documentation repository (`Eluvixos/docs`).

## What Is Worth Building

- Keep documentation accurate, concise, and synchronized with `Eluvixos/eluvixos`, `Eluvixos/router`, and `Eluvixos/spec`.
- Avoid broken internal/external links and stale `axonwall/*` branding where `Eluvixos/*` is canonical.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
