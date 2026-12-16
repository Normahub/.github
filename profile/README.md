<p align="right"><strong>English</strong> · <a href="./README.ru.md">Русский</a></p>

<div align="center">
  <a href="https://github.com/normahub/mcpsheriff">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/hero-en-dark.png" />
      <img src="../docs/assets/hero-en-light.png" alt="Norma Open Source: AI Agent Security and MCP Tooling" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://pypi.org/project/mcpsheriff/"><img src="https://img.shields.io/pypi/v/mcpsheriff?style=flat-square&logo=pypi&logoColor=white&color=3B82F6" alt="mcpsheriff on PyPI" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.normahubcc/mcpsheriff"><img src="https://img.shields.io/badge/MCP_Registry-mcpsheriff-10B981?style=flat-square" alt="Official MCP Registry" /></a>
  <a href="https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor"><img src="https://img.shields.io/badge/GitHub%20Marketplace-mcpsheriff%20v2-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="mcpsheriff on GitHub Marketplace" /></a>
  <a href="https://normahub.github.io/mcpsheriff/"><img src="https://img.shields.io/badge/Live_Audit_Hub-117_Servers-0F172A?style=flat-square" alt="Live 117-Server Audit Hub" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot"><img src="https://vsmarketplacebadges.dev/version-short/normahub.1c-copilot.svg" alt="1C Copilot VS Marketplace" /></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%26%20Apache--2.0-64748B?style=flat-square" alt="MIT & Apache-2.0 Licenses" /></a>
</p>

Norma builds deterministic security scanners, Model Context Protocol servers, domain-specific static analyzers, and IDE setup utilities under permissive open-source licenses (MIT and Apache-2.0). We prioritize offline checks, explicit threat models, client-side data masking, and zero telemetry across every tool.

## Flagship Open-Source Tools

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/Normahub/dictator-liberated">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/card-dictator-en-dark.png" />
          <img src="../docs/assets/card-dictator-en-light.png" alt="dictator-liberated: Clean-room desktop AI agent in an isolated QEMU VM for Windows &amp; Linux with live VNC and offline Whisper" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahub/mcpsheriff">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/card-sheriff-en-dark.png" />
          <img src="../docs/assets/card-sheriff-en-light.png" alt="mcpsheriff: Zero-LLM security auditor for MCP servers, IDE configs, skills, hooks, and OAuth 2.1" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/normahub/1c-bsl-ai-copilot">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/card-1c-en-dark.png" />
          <img src="../docs/assets/card-1c-en-light.png" alt="1c-bsl-ai-copilot: 18 offline MCP tools and IDE assistant for 1C:Enterprise 8, BSL, EDT, and CFE" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahub/mcp-server-normahub">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/card-mcp-en-dark.png" />
          <img src="../docs/assets/card-mcp-en-light.png" alt="mcp-server-normahub: Official MCP 2025-11 Server" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/normahub/install_scripts">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/card-install-en-dark.png" />
          <img src="../docs/assets/card-install-en-light.png" alt="install_scripts: Zero-dependency installers and 0600 permission doctor for 7 AI CLIs" width="100%" />
        </picture>
      </a>
    </td>
    <td width="50%">
      <a href="https://github.com/normahub/normahub-vscode-extension">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/card-vscode-en-dark.png" />
          <img src="../docs/assets/card-vscode-en-light.png" alt="normahub-vscode-extension: Native VS Code &amp; Cursor Language Model Provider (BYOK) with OS SecretStorage" width="100%" />
        </picture>
      </a>
    </td>
  </tr>
</table>

## Quick Start: Dictator Liberated (`v1.0.0`)

Clean-room desktop AI assistant for **Windows** and **Linux** (`Rust`, `Tauri v2`, `React 19`, `Apache-2.0`) running inside an isolated Debian QEMU VM (`KVM` / `WHPX` / `TCG`) with a zero-secret host proxy, live in-chat RFB 3.8 VNC split-pane, 100% offline `faster-whisper` dictation, Telegram bridge, and `BYOM` (`Ollama`, `LM Studio`, or any OpenAI-compatible API).

| Platform | Package / Format | Direct Download |
| :--- | :--- | :--- |
| **Windows 10/11 (`x64`)** | NSIS Setup (recommended) · MSI | [Download `Dictator_1.0.0_x64-setup.exe`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/Dictator_1.0.0_x64-setup.exe) · [`MSI`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/Dictator_1.0.0_x64_en-US.msi) |
| **Ubuntu / Debian (`x86_64`)** | `.deb` package | [Download `Dictator_1.0.0_amd64.deb`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/Dictator_1.0.0_amd64.deb) |
| **Fedora / RHEL (`x86_64`)** | `.rpm` package | [Download `.rpm`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/dictator-liberated-desktop-1.0.0-1.fc41.x86_64.rpm) |
| **Checksums &amp; Repo** | Integrity · Source | [`SHA256SUMS`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/SHA256SUMS) · [`Normahub/dictator-liberated`](https://github.com/Normahub/dictator-liberated) |

```bash
# Verify checksum and install on Ubuntu / Debian
sha256sum -c SHA256SUMS --ignore-missing
sudo apt install ./Dictator_1.0.0_amd64.deb

# Or preview UI mocks locally in 30 seconds:
# git clone https://github.com/Normahub/dictator-liberated.git && cd dictator-liberated && pnpm install && pnpm dev:mock
```

Share first-run boot reports in [GitHub Discussions #6](https://github.com/Normahub/dictator-liberated/discussions/6) or follow release updates in [`@nhubcc`](https://t.me/nhubcc).

## Public Repositories

| Repository | Purpose | Status |
| :--- | :--- | :--- |
| [`dictator-liberated`](https://github.com/Normahub/dictator-liberated) | Cross-platform clean-room AI desktop assistant in an isolated QEMU VM (`KVM`/`WHPX`), live VNC split-pane, offline `faster-whisper`, Host MCP & Telegram bridge (`Rust` / `Tauri v2`) | Active (`v1.0.0`, [Releases](https://github.com/Normahub/dictator-liberated/releases)) |
| [`mcpsheriff`](https://github.com/normahub/mcpsheriff) | Zero-LLM offline security auditor for MCP servers, AI skills, IDE configs, hooks, and OAuth 2.1 RFC 9728 (40 rules) | Active (`v2.0.5`, [Marketplace](https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor)) |
| [`1c-bsl-ai-copilot`](https://github.com/normahub/1c-bsl-ai-copilot) | 1C:Enterprise 8 (`BSL`, `EDT`, OneScript) AI Copilot and 18 offline MCP tools (`ITS`, `SKD`, `CFE`, `YAxUnit`, `TechLog`, `DLP`) | Active (`v2.0.0`, [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot)) |
| [`mcp-server-normahub`](https://github.com/normahub/mcp-server-normahub) | MCP (`2025-11`) server over stdio and Streamable HTTP (`@normahub/mcp-server`) | Active (`v1.0.0`, `npm` / `GHCR`) |
| [`install_scripts`](https://github.com/normahub/install_scripts) | POSIX `sh` and PowerShell installers plus read-only `0600` diagnostics for 7 AI coding CLIs | Active (`v1.0.0`) |
| [`code-review-action`](https://github.com/normahub/code-review-action) | Automated pull request code review GitHub Action (`uses: normahub/code-review-action@v1`) | Active (`v1.0.1`, [Marketplace](https://github.com/marketplace/actions/normahub-ai-code-review)) |
| [`normahub-vscode-extension`](https://github.com/normahub/normahub-vscode-extension) | Native VS Code and Cursor Language Model Provider (`BYOK`) using OS `SecretStorage` | Active (`v2.0.0`, [Open VSX](https://open-vsx.org/extension/normahub/normahub-ai-gateway)) |
| [`homebrew-tap`](https://github.com/normahub/homebrew-tap) | Official Homebrew formulae backed by `SHA256SUMS` verification | Active |

---

<p align="center">
  <a href="https://normahub.github.io/mcpsheriff/">Live MCP Audit Hub</a> ·
  <a href="../SECURITY.md">Security Policy</a> ·
  <a href="../CONTRIBUTING.md">Contributing</a> ·
  <a href="./README.ru.md">Русская версия</a>
</p>
