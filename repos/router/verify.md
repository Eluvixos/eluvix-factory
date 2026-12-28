# Eluvix AI Router — Verification

Before opening or approving a PR in `Eluvixos/router`, run and pass:

```bash
pnpm --filter @eluvix/router-core build && pnpm --filter @eluvix/router-core test
pnpm --filter nextjs test
pnpm --filter @eluvix/desktop build
pnpm --filter nextjs build
pnpm --filter githubio build
```

Do not weaken or delete existing tests to make a change pass. Summarize exactly which commands ran and their outcomes in the PR description.
