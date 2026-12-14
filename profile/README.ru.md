<p align="right"><a href="./README.md">English</a> · <strong>Русский</strong></p>

<div align="center">
  <a href="https://github.com/normahub/mcpsheriff">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="../docs/assets/hero-dark.png" />
      <img src="../docs/assets/hero-light.png" alt="Norma Open Source: безопасность AI-агентов и инструменты MCP" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <a href="https://pypi.org/project/mcpsheriff/"><img src="https://img.shields.io/pypi/v/mcpsheriff?style=flat-square&logo=pypi&logoColor=white&color=3B82F6" alt="mcpsheriff on PyPI" /></a>
  <a href="https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor"><img src="https://img.shields.io/badge/GitHub%20Marketplace-mcpsheriff%20v2-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="mcpsheriff on GitHub Marketplace" /></a>
  <a href="https://normahub.github.io/mcpsheriff/"><img src="https://img.shields.io/badge/Live_Audit_Hub-117_Servers-0F172A?style=flat-square" alt="Live 117-Server Audit Hub" /></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot"><img src="https://vsmarketplacebadges.dev/version-short/normahub.1c-copilot.svg" alt="1C Copilot VS Marketplace" /></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%26%20Apache--2.0-64748B?style=flat-square" alt="Лицензии MIT и Apache-2.0" /></a>
</p>

Команда Norma развивает открытые инструменты с фокусом на локальную проверку, статический анализ без облачных вызовов и безопасное хранение ключей под открытыми лицензиями MIT и Apache-2.0. Все основные репозитории включают тесты и автоматические проверки в CI.

## Быстрый старт: аудит MCP и скиллов (`mcpsheriff`)

Проверить локальные конфиги MCP (`.mcp.json`, `claude_desktop_config.json`, `.cursor/mcp.json`), файлы скиллов (`SKILL.md`, `.cursor/rules`) и хуки (`.claude/settings.json`) можно одной локальной командой без обращений к LLM:

```bash
uvx mcpsheriff scan --compliance owasp-mcp
```

Пакеты публикуются на [PyPI](https://pypi.org/project/mcpsheriff/), через `brew install normahub/tap/mcpsheriff`, образ `ghcr.io/normahub/mcpsheriff:2.0.5` и в [GitHub Marketplace](https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor). Результаты проверки 117 публичных MCP-серверов доступны на [normahub.github.io/mcpsheriff](https://normahub.github.io/mcpsheriff/).

## Новый релиз: Dictator Liberated (`v1.0.0`)

Кроссплатформенный clean-room десктопный ИИ-помощник для Windows и Linux (`Rust`, `Tauri v2`, `React 19`, `Apache-2.0`) с изолированной Debian-ВМ на QEMU (`KVM` / `WHPX` / `TCG`), нулевыми секретами внутри гостя (`HostHttpProxy`), живым VNC-окном сбоку от чата, офлайн-голосом `faster-whisper`, мостом в Telegram и честным BYOM (`Ollama`, `LM Studio`, свой ключ или OAuth NormaHub): [`Normahub/dictator-liberated`](https://github.com/Normahub/dictator-liberated).

## Публичные репозитории

| Репозиторий | Назначение | Статус |
| :--- | :--- | :--- |
| [`dictator-liberated`](https://github.com/Normahub/dictator-liberated) | Десктопный clean-room ИИ-помощник с изолированной QEMU-ВМ, живым VNC в чате, офлайн-диктовкой (`faster-whisper`), Host MCP и Telegram-мостом (`Rust` / `Tauri v2`) | Активен (`v1.0.0`, [Релизы](https://github.com/Normahub/dictator-liberated/releases)) |
| [`mcpsheriff`](https://github.com/normahub/mcpsheriff) | Zero-LLM сканер безопасности MCP-серверов, IDE-конфигов, скиллов, хуков и OAuth 2.1 RFC 9728 (40 правил) | Активен (`v2.0.5`, [Marketplace](https://github.com/marketplace/actions/mcpsheriff-mcp-skills-hooks-security-auditor)) |
| [`1c-bsl-ai-copilot`](https://github.com/normahub/1c-bsl-ai-copilot) | AI-ассистент для 1С:Предприятие 8 (`BSL`, `EDT`, OneScript) и 18 локальных MCP-инструментов (`ИТС`, `СКД`, `CFE`, `YAxUnit`, `ТЖ`, `DLP`) | Активен (`v2.0.0`, [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=normahub.1c-copilot)) |
| [`mcp-server-normahub`](https://github.com/normahub/mcp-server-normahub) | MCP-сервер спецификации `2025-11` для stdio и Streamable HTTP (`@normahub/mcp-server`) | Активен (`v1.0.0`, `npm` / `GHCR`) |
| [`install_scripts`](https://github.com/normahub/install_scripts) | POSIX `sh` и PowerShell-установщики с проверкой прав `0600` для 7 AI CLI и редакторов | Активен (`v1.0.0`) |
| [`code-review-action`](https://github.com/normahub/code-review-action) | GitHub Action для автоматического ревью Pull Request (`uses: normahub/code-review-action@v1`) | Активен (`v1.0.1`, [Marketplace](https://github.com/marketplace/actions/normahub-ai-code-review)) |
| [`normahub-vscode-extension`](https://github.com/normahub/normahub-vscode-extension) | Нативный BYOK-провайдер для VS Code и Cursor с хранением ключей в системном `SecretStorage` | Активен (`v2.0.0`, [Open VSX](https://open-vsx.org/extension/normahub/normahub-ai-gateway)) |
| [`homebrew-tap`](https://github.com/normahub/homebrew-tap) | Официальный Homebrew tap для `mcpsheriff` с проверкой `SHA256SUMS` | Активен |

---

<p align="center">
  <a href="https://normahub.github.io/mcpsheriff/">Live MCP Audit Hub</a> ·
  <a href="../SECURITY.md">Политика безопасности</a> ·
  <a href="../CONTRIBUTING.md">Участие в разработке</a> ·
  <a href="./README.md">English version</a>
</p>
