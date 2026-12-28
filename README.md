# Eluvix Ecosystem Software Factory

Autonomous software factory for **EluvixOS** and the entire **Eluvix** ecosystem, built as a thin deployment of [`Vigil-SOC/vigil-factory`](https://github.com/Vigil-SOC/vigil-factory) (`#release`).

Every repository has its own `factory.config.json`, `principles.md`, and `verify.md` under `repos/<name>/`, selected via `FACTORY_ROOT`. The root directory (`./`) defaults to `Eluvixos/eluvixos`.

## Managed Repositories

| Directory | GitHub Repository | Verification Gate |
| :--- | :--- | :--- |
| `./` & `repos/eluvixos/` | `Eluvixos/eluvixos` | `pnpm test:ci`, `go test ./...` |
| `repos/eluvix/` | `Eluvixos/eluvix` | `pnpm build && pnpm test` |
| `repos/router/` | `Eluvixos/router` | `router-core`, `nextjs`, `desktop`, `githubio` builds & tests |
| `repos/plugins/` | `Eluvixos/plugins` | Catalog schema & plugin manifest validation |
| `repos/charts/` | `Eluvixos/charts` | `helm lint` + `verify-image-digests.py --strict` |
| `repos/eluvix.com/` | `Eluvixos/eluvix.com` | `pnpm build` static export |
| `repos/docs/` | `Eluvixos/docs` | Documentation link & structure checks |
| `repos/spec/` | `Eluvixos/spec` | Specification integrity checks |
| `repos/example_plugins/` | `Eluvixos/example_plugins` | Example plugin manifest & build checks |

## Local Usage

```bash
npm install

# Validate all deployments
npm run check:all

# Dry-run a single ecosystem repository
FACTORY_ROOT=repos/router npx factory run --dry-run

# Dry-run every ecosystem repository
npm run dry-run:all
```

## GitHub Actions Secrets

Configure these secrets in repository settings before enabling scheduled runs in `.github/workflows/factory.yml`:

- `FACTORY_GH_TOKEN` — PAT with `repo` scope across the target `Eluvixos/*` repositories.
- `CURSOR_API_KEY` — Required when running with `worker.kind: "cursor"` (default).
- `CLAUDE_CODE_OAUTH_TOKEN` — Required when overriding `worker` to `claude-code`.

## Updating the Engine

Because this repo tracks `github:Vigil-SOC/vigil-factory#release` without a lockfile, run `npm update` to pull the latest CI-verified factory engine release.
