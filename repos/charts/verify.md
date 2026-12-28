# EluvixOS Helm Charts — Verification

Before opening or approving a PR in `Eluvixos/charts`, run and pass:

```bash
helm lint charts/*
python3 scripts/verify-image-digests.py --strict
```

Do not weaken or delete existing tests to make a change pass. Summarize exactly which commands ran and their outcomes in the PR description.
