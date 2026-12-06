# Политика безопасности (Security Policy)

## Поддерживаемые проекты и версии

Мы выпускаем обновления безопасности для всех активных публичных инструментов
экосистемы **NormaHub**:

| Проект | Актуальная ветка |
| --- | --- |
| [`install_scripts`](https://github.com/normahubcc/install_scripts) | `v1.x` (`master`) |
| [`normahub-vscode-extension`](https://github.com/normahubcc/normahub-vscode-extension) | `v2.x` (`main`) |
| [`mcp-server-normahub`](https://github.com/normahubcc/mcp-server-normahub) | `v1.x` (`main`) |
| [`mcpsheriff`](https://github.com/normahubcc/mcpsheriff) | `v1.x` (`main`) |
| [`code-review-action`](https://github.com/normahubcc/code-review-action) | `v1` (`v1.x.x`) |
| [`1c-bsl-ai-copilot`](https://github.com/normahubcc/1c-bsl-ai-copilot) | `v1.1.x` (pre-release) |

## Сообщение об уязвимости

Если вы обнаружили потенциальную уязвимость в инструментах, MCP-серверах,
расширениях IDE или API-шлюзе **NormaHub**:

1. **Не публикуйте** детали уязвимости в публичных GitHub Issues или PR.
2. Отправьте отчёт на адрес
   [security@normahub.cc](mailto:security@normahub.cc) (резервный адрес:
   [manager@normahub.cc](mailto:manager@normahub.cc)).
3. Укажите по возможности:
   - затронутый репозиторий, версию или SHA коммита;
   - шаги воспроизведения или минимальный PoC;
   - оценку влияния (SSRF, утечка секрета, XSS в Webview, DNS rebinding и т.д.).

Мы подтверждаем получение отчёта в течение **24 часов**, согласовываем сроки
патча и уведомляем автора отчёта до публикации исправления.

## Базовая гигиена для контрибьюторов

- Ключи `NORMAHUB_API_KEY` хранятся только в OS `SecretStorage` или файлах с
  правами `0600` (`umask 077`), никогда в открытом тексте настроек, логах или
  аргументах `argv` (`ps`).
- Локальные HTTP/MCP серверы по умолчанию слушают только `127.0.0.1` и
  проверяют заголовки `Host`/`Origin` с `timingSafeEqual` авторизацией.
