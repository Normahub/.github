# Security Policy

## Supported Projects and Branches

Security patches ship for all active public Norma repositories:

| Repository | Supported Branch / Track |
| --- | --- |
| [`mcpsheriff`](https://github.com/normahubcc/mcpsheriff) | `v2.x` (`main`) |
| [`1c-bsl-ai-copilot`](https://github.com/normahubcc/1c-bsl-ai-copilot) | `v2.x` (`main`) |
| [`mcp-server-normahub`](https://github.com/normahubcc/mcp-server-normahub) | `v1.x` (`main`) |
| [`normahub-vscode-extension`](https://github.com/normahubcc/normahub-vscode-extension) | `v2.x` (`main`) |
| [`install_scripts`](https://github.com/normahubcc/install_scripts) | `v1.x` (`master`) |
| [`code-review-action`](https://github.com/normahubcc/code-review-action) | `v1` (`main`) |

## Reporting a Vulnerability

If you identify a vulnerability in a CLI tool, MCP server, IDE extension, CI action, or API integration:

1. **Do not disclose** exploit details in public GitHub issues or pull requests.
2. Email [security@normahub.cc](mailto:security@normahub.cc) (fallback: [manager@normahub.cc](mailto:manager@normahub.cc)).
3. Include where possible:
   - affected repository, release version, or commit SHA;
   - minimal reproduction steps or proof-of-concept;
   - expected impact scope (SSRF, secret leak, webview XSS, DNS rebinding, path traversal).

Reports are acknowledged within **24 hours**, patched on a coordinated timeline, and verified with the reporter before public advisory release.

## Contributor Hygiene

- Store credentials (`NORMAHUB_API_KEY`, provider tokens) only in OS `SecretStorage` or `0600` (`umask 077`) files; never place them in plaintext config, logs, or CLI `argv` flags visible in `ps`.
- Bind local HTTP/MCP servers to `127.0.0.1` by default and enforce `Host`/`Origin` validation with `timingSafeEqual` token comparison.
