# EluvixOS — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/eluvixos`](https://github.com/Eluvixos/eluvixos).

## Scope

EluvixOS monorepo (`Eluvixos/eluvixos`) — unified NGFW, OpenZFS NAS, K3s Kubernetes, KVM/LXC virtualization, and Vigilante cyber-defense operating system.

## What Is Worth Building

- Keep `core-firewall` lean and opt-in extensions decoupled.
- Maintain strict parity between TypeScript schemas/compilers (`@eluvixos/lib`) and the Go daemon (`apps/eluvixd`).
- Honor dual-allowlist compatibility during `axonwall/*` -> `Eluvixos/*` transitions.
- Never weaken or delete existing unit/integration tests.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
