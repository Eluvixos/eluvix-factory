# Eluvix Sovereign AI Brain — Factory Principles

These principles govern grooming, implementation, and review for [`Eluvixos/eluvix`](https://github.com/Eluvixos/eluvix).

## Scope

Eluvix Sovereign AI Brain v2.0 (`Eluvixos/eluvix`) — sovereign personal intelligence, WebAuthn approvals, encrypted episodic memory, voice-mux, and plugin runtime.

## What Is Worth Building

- Enforce fail-closed security invariants (single-use WebAuthn challenges, least-privilege plugin scopes, DEK-encrypted memory).
- Maintain clean container builds and `v`-prefixed semver image tagging.
- Keep `pnpm build` and all Vitest suites green.

## Refile Rules

- If an issue belongs in another Eluvix ecosystem repository, refile it to the matching repo in `groom.refileRepos`.
- Disk provisioner/partitioner/Day-2 lifecycle engine issues belong in `axonwall/myelin`.
- Lean Axonwall NGFW appliance issues belong in `axonwall/axonwall`.

## Sizing

Size each implementable issue so a single agent run can build, test, and verify it cleanly inside `maxRunMinutes`. Split larger efforts into focused, independently verifiable PRs.
