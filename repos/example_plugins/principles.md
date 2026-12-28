# EluvixOS Example Plugins — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/example_plugins`](https://github.com/Eluvixos/example_plugins).

## Scope

Reference example plugins (`Eluvixos/example_plugins`) demonstrating the EluvixOS plugin contract.

## What Is Worth Building

- Keep examples minimal, idiomatic, and aligned with current `Eluvixos/plugins` manifest schemas.
- Ensure every example validates and builds cleanly without undocumented prerequisites.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
