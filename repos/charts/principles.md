# EluvixOS Helm Charts — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/charts`](https://github.com/Eluvixos/charts).

## Scope

EluvixOS and Eluvix Helm charts (`Eluvixos/charts`).

## What Is Worth Building

- No floating image tags (`:latest`). Every chart image must be pinned to an immutable `sha256:...` digest.
- Keep `Chart.yaml` versions bumped cleanly on every release or digest/template change.
- Verify anonymous registry pulls for public charts.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
