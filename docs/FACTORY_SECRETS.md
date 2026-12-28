# Factory Secrets & Engine Upstream Tracking

## Required GitHub Actions Secrets

Configure these repository secrets in **Settings → Secrets and variables → Actions** for `Eluvixos/eluvix-factory` before enabling scheduled ticks in `.github/workflows/factory.yml`:

| Secret | Required | Purpose |
| :--- | :--- | :--- |
| `FACTORY_GH_TOKEN` | Yes | Personal Access Token with `repo` scope across target `Eluvixos/*` repositories (and read access to `axonwall/myelin` for refile checks). |
| `CURSOR_API_KEY` | When `worker.kind: "cursor"` (default) | API key for Cursor Cloud Agents. |
| `CLAUDE_CODE_OAUTH_TOKEN` | When overriding `worker: "claude-code"` | Long-lived token from `claude setup-token` for running Claude Code sessions in GitHub Actions. |

## Engine Dependency Tracking

`package.json` currently consumes the upstream factory engine:

```json
"vigil-factory": "github:Vigil-SOC/vigil-factory#release"
```

- **Current recommendation:** Keep `github:Vigil-SOC/vigil-factory#release` so `npm update` automatically tracks CI-verified engine releases without maintaining a divergent fork.
- **Alternative:** If Eluvix-specific engine changes are required that cannot be upstreamed, switch to `github:axonwall/vigil-factory` (or an `Eluvixos/vigil-factory` fork) and pin a commit SHA.
