# EluvixOS Specifications — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/spec`](https://github.com/Eluvixos/spec).

## Scope

Canonical immutable specifications for EluvixOS (`Eluvixos/spec`).

## What Is Worth Building

- Maintain clear, unambiguous normative requirements (`FR-*`, `NFR-*`, invariants).
- Keep specification integrity checks and `CODEOWNERS` / governance rules intact.
- Do not put implementation code in this repository; refile implementation work to the relevant code repo.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
