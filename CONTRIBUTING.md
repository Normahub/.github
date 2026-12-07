# Contributing

Bug reports, regression fixtures, and pull requests are welcome across all public Norma repositories. Before starting, review the [Code of Conduct](./CODE_OF_CONDUCT.md) and [Security Policy](./SECURITY.md).

## Workflow

1. Fork the target repository and create a branch from `main` (or `master` on `install_scripts`):

   ```sh
   git checkout -b fix/short-description
   ```

2. Run the verification suite for the repository stack:
   - Python (`mcpsheriff`): `ruff check .`, `mypy --strict mcpsheriff`, `pytest --cov=mcpsheriff --cov-fail-under=85`, `python3 evals/run_evals.py`.
   - TypeScript and Node (`1c-bsl-ai-copilot`, `mcp-server-normahub`, `normahub-vscode-extension`): `npm run compile`, `npm test`, `biome check` / `tsc --noEmit`, `ruff check sidecar/ scripts/` where present.
   - Shell (`install_scripts`): `python3 scripts/build.py --check`, `sha256sum -c SHA256SUMS`, `shellcheck --severity=style -s sh`, `ruff check`, plus `sh` and `bash` smoke runs.
   - Documentation: `markdownlint` clean with valid relative/HTTPS links.
3. Format commit messages using Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`).
4. Paste local test and lint output into the pull request checklist.

## Engineering Rules

- Zero-secret by default: never commit API keys, tokens, internal paths, or customer data in code, tests, fixtures, or screenshots.
- Boundary regression coverage: include tests for offline/fail-closed behavior, `0600` file permissions, `BOM/CRLF`, or SSRF/path-jail guards where applicable.
- Single source of truth: edit source files (`src/`) and regenerate build artifacts rather than patching compiled bundles directly.
