# Настройка прокси и локального MCP для Cursor, Claude Code и Codex в терминале Windows, macOS и Linux

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/guides/ai-coding-tools-proxy/)**.

- **Language**: `ru` (Русский) · **Cluster**: `ai` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Linux · YiVPN v1.0.14 (sing-box 1.14.3) / yivpn-agent-cli v2.2.1
- **Keywords**: Claude Code прокси терминал, Cursor Codex proxy NO_PROXY, MCP сервер yivpn-agent-cli, Global TUN Wintun utun, Smart Split Госуслуги Сбербанк, sing-box 1.14.3 Docker WSL2

## Key Takeaways (TL;DR)

- Режим A (yivpn-agent-cli v2.2.1) поднимает локальный прокси на 127.0.0.1:10808 с аутентификацией на ключах Ed25519, защитой SSH-сессий autoRestoreWatchdog и бесплатным CLI-триалом 90 минут / 1 GiB без карты.
- Режим B в YiVPN Desktop v1.0.14 объединяет драйвер Layer-3 Global TUN (Wintun / utun) на офлайн-ядре sing-box 1.14.3 и локальный MCP-мост 127.0.0.1:38419 с токеном YIVPN_MCP_TOKEN.
- Инструменты MCP preview_routing_rules и rollback_routing_rules позволяют AI-агентам безопасно проверять сетевые маршруты и откатывать правила без доступа к вашему коду.
- Профиль singbox-smart-split оставляет Госуслуги, Сбербанк, Т-Банк, Ozon, Яндекс, домен .ru и сети Docker/LAN напрямую, а международные API направляет через Hysteria2 или VLESS+REALITY.

## Overview

Разработчики в России нередко сталкиваются с разрывом в поведении рабочего окружения: браузер уже открывает документацию, а **Claude Code**, **OpenAI Codex CLI**, **Cursor** и команды `git` в терминале падают с `ETIMEDOUT` или обрывают поток SSE. Причина в том, что рантаймы Node.js, Python и Go игнорируют системный HTTP-прокси ОС. Ниже — практическая схема для Windows PowerShell, macOS `zsh` и Linux/Docker через **Режим A (`yivpn-agent-cli v2.2.1`)** и **Режим B (YiVPN Desktop v1.0.14 + локальный MCP)**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Почему системный прокси не работает для Claude Code, Cursor и Codex](https://yivpn.net/ru/guides/ai-coding-tools-proxy/#why-system-proxy-fails-for-cli)
- [2. Режим A: headless-демон yivpn-agent-cli v2.2.1 на 127.0.0.1:10808](https://yivpn.net/ru/guides/ai-coding-tools-proxy/#mode-a-yivpn-agent-cli)
- [3. Режим B: Layer-3 Global TUN и локальный MCP 127.0.0.1:38419](https://yivpn.net/ru/guides/ai-coding-tools-proxy/#mode-b-global-tun-local-mcp)
- [4. Smart Split: Госуслуги, Сбербанк, Т-Банк, Ozon, Яндекс и Docker напрямую](https://yivpn.net/ru/guides/ai-coding-tools-proxy/#smart-split-russian-services-docker)
- [5. Проверка маршрута, бесплатный лимит 90 минут и тариф YiPro](https://yivpn.net/ru/guides/ai-coding-tools-proxy/#verification-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# Linux / macOS zsh: экспорт переменных только для текущей сессии терминала
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.ru,.local"

# Проверка доступности API перед запуском claude или codex
curl -I --max-time 5 https://api.anthropic.com
```

```json
{
  "mcpServers": {
    "yivpn-network": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: В чём разница между yivpn-agent-cli (Режим A) и Global TUN в YiVPN Desktop (Режим B)?**

Режим A (yivpn-agent-cli v2.2.1) запускает изолированный прокси на 127.0.0.1:10808 для серверов Linux, headless-контейнеров и систем без прав администратора, защищая текущую SSH-сессию через autoRestoreWatchdog. Режим B в YiVPN v1.0.14 перехватывает трафик всех процессов ОС на уровне L3 (Wintun/utun) и добавляет локальный MCP-сервер 127.0.0.1:38419 для Cursor и Claude Code.

**Q: Безопасно ли подключать AI-агента к локальному MCP-серверу 127.0.0.1:38419?**

Да. Локальный MCP-мост слушает только loopback-адрес 127.0.0.1, требует заголовок авторизации с YIVPN_MCP_TOKEN и работает исключительно в плоскости сетевой маршрутизации (диагностика канала, preview_routing_rules, rollback_routing_rules), не читая файлы репозитория.

**Q: Не сломает ли Global TUN доступ к Госуслугам, Сбербанку, Т-Банку и локальному Docker?**

Нет. Встроенная база правил singbox-smart-split автоматически пускает в прямой канал (direct) подсети 127.0.0.0/8 и RFC1918, мосты Docker, зону .ru, а также Госуслуги, Сбербанк, Т-Банк, Ozon и сервисы Яндекса — без отключения туннеля.

**Q: Сколько бесплатных минут доступно в день и сколько устройств поддерживает тариф YiPro?**

На тарифе без подписки предоставляется 90 активных минут ежедневно без почты и карты; таймер ставится на паузу при отключении и сбрасывается в 19:00 МСК (16:00 UTC). Подписка YiPro стоит $2.99/мес ($6.99/квартал или $21.99/год) и работает одновременно на 3 устройствах.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Настройка прокси и локального MCP для Cursor, Claude Code и Codex в терминале Windows, macOS и Linux](https://yivpn.net/ru/guides/ai-coding-tools-proxy/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
