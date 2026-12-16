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

## Быстрый старт: Dictator Liberated (`v1.0.0`)

Кроссплатформенный clean-room десктопный ИИ-помощник для **Windows** и **Linux** (`Rust`, `Tauri v2`, `React 19`, `Apache-2.0`) в изолированной Debian-ВМ на QEMU (`KVM` / `WHPX` / `TCG`): нулевые секреты внутри гостя (`HostHttpProxy`), живой VNC-экран в чате, 100% офлайн-диктовка (`faster-whisper`), мост Telegram и `BYOM` (`Ollama`, `LM Studio` или любой OpenAI-совместимый API).

| Платформа | Формат пакета | Прямая ссылка |
| :--- | :--- | :--- |
| **Windows 10/11 (`x64`)** | Установщик NSIS (рекомендуется) · MSI | [Скачать `Dictator_1.0.0_x64-setup.exe`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/Dictator_1.0.0_x64-setup.exe) · [`MSI`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/Dictator_1.0.0_x64_en-US.msi) |
| **Ubuntu / Debian (`x86_64`)** | Пакет `.deb` | [Скачать `Dictator_1.0.0_amd64.deb`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/Dictator_1.0.0_amd64.deb) |
| **Fedora / RHEL (`x86_64`)** | Пакет `.rpm` | [Скачать `.rpm`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/dictator-liberated-desktop-1.0.0-1.fc41.x86_64.rpm) |
| **Проверка и репозиторий** | Контрольные суммы · Исходники | [`SHA256SUMS`](https://github.com/Normahub/dictator-liberated/releases/download/v1.0.0/SHA256SUMS) · [`Normahub/dictator-liberated`](https://github.com/Normahub/dictator-liberated) |

```bash
# Проверка контрольной суммы и установка на Ubuntu / Debian
sha256sum -c SHA256SUMS --ignore-missing
sudo apt install ./Dictator_1.0.0_amd64.deb

# Или предпросмотр UI без запуска ВМ за 30 секунд:
# git clone https://github.com/Normahub/dictator-liberated.git && cd dictator-liberated && pnpm install && pnpm dev:mock
```

Отчёты о первом запуске принимаем в [GitHub Discussions #6](https://github.com/Normahub/dictator-liberated/discussions/6), обновления выходят в [`@nhubcc`](https://t.me/nhubcc).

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
