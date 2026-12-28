# Eluvix AI Router — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/router`](https://github.com/Eluvixos/router).

## Scope

Eluvix AI Router (`Eluvixos/router`) — tokenomics mitigation and multimodal AI routing OS, Switchyard L7 balancer, MCP server, and Visual Node Routing Editor.

## What Is Worth Building

- Preserve the browser-safe client bundle boundary in `@eluvix/router-core` (zero `node:*` imports in client-imported modules).
- Keep SSRF guards, two-layer API auth, and `x-eluvix-hops` loop firewall intact.
- Synchronize documentation (`docs-data.ts`, `apps/githubio/src/app/docs/*.mdx`, `README.md`) with every feature/API change.
- Follow `AGENTS.md` pre-commit build and test gates.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
