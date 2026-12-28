# EluvixOS Official Plugins — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/plugins`](https://github.com/Eluvixos/plugins).

## Scope

EluvixOS official plugin catalog (`Eluvixos/plugins`).

## What Is Worth Building

- Ensure every `plugin.json` manifest passes catalog schema validation.
- Use canonical `Eluvixos/*` paths and URLs for new and updated plugins.
- Keep plugin declarations deterministic and free of legacy hardcoded paths.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
