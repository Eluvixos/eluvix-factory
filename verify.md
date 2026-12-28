# EluvixOS — Verification

Before opening or approving a PR in `Eluvixos/eluvixos`, run and pass:

```bash
pnpm test:ci
(cd apps/eluvixd && go test ./...)
```

Do not weaken or delete existing tests to make a change pass. Summarize exactly which commands ran and their outcomes in the PR description.
