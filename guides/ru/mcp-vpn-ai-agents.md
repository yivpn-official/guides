# Что такое MCP VPN и безголовый API: автоматическая сеть для ИИ-агентов без ручной настройки

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/guides/mcp-vpn-ai-agents/)**.

- **Language**: `ru` (Русский) · **Cluster**: `ai` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: MCP VPN для ИИ-агентов, yivpn-agent-cli v2.2.1, локальный MCP 127.0.0.1:38419, sing-box 1.14.3 Smart Split, безголовый VPN API, Claude Code Cursor сетевой мост

## Key Takeaways (TL;DR)

- MCP VPN превращает управление сетью, диагностику туннеля и правила раздельной маршрутизации в типизированные инструменты Model Context Protocol, позволяя Claude Code, Cursor и Codex устранять сетевые таймауты без ручного вмешательства.
- Режим A (yivpn-agent-cli v2.2.1) работает без GUI на локальном прокси 127.0.0.1:10808 с подписью ed25519-v1, защитой SSH-сессии autoRestoreWatchdog и бесплатным триалом $0 на 90 минут / 1 GiB.
- Режим B в YiVPN Desktop v1.0.14 открывает локальный MCP-мост 127.0.0.1:38419 с токеном YIVPN_MCP_TOKEN и атомарными инструментами preview_routing_rules, apply_routing_rules (блокировка policyVersion) и rollback_routing_rules.
- Встроенное офлайн-ядро sing-box 1.14.3 с базой singbox-smart-split оставляет .ru, Госуслуги, Сбербанк, Т-Банк, Ozon и Яндекс напрямую, а трафик API направляет через Hysteria2 или VLESS+REALITY.

## Overview

Автономные среды разработки и CLI-агенты — **Claude Code**, **Cursor** и **OpenAI Codex** — регулярно сталкиваются с обрывами SSE-потоков, таймаутами реестров пакетов и ограничениями маршрутизации на корпоративных сетях. **MCP VPN** решает эту задачу на уровне архитектуры: клиент переводит состояние туннеля, телеметрию и правила раздельной маршрутизации в формат инструментов **Model Context Protocol (MCP)**, позволяя агенту безопасно диагностировать и исправлять сетевые сбои через локальный API без доступа к вашим исходникам.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Архитектура MCP VPN и два режима работы](https://yivpn.net/ru/guides/mcp-vpn-ai-agents/#mcp-vpn-architecture)
- [2. Режим A: безголовый API и CLI yivpn-agent-cli v2.2.1](https://yivpn.net/ru/guides/mcp-vpn-ai-agents/#mode-a-headless-cli)
- [3. Режим B: локальный MCP-сервер 127.0.0.1:38419 и атомарный откат правил](https://yivpn.net/ru/guides/mcp-vpn-ai-agents/#mode-b-desktop-mcp)
- [4. Smart Split для РФ, квота и тарифы YiPro](https://yivpn.net/ru/guides/mcp-vpn-ai-agents/#smart-split-and-pricing)

## Copyable Diagnostic & Config Snippets

```bash
# Загрузка автономного ESM-рантайма yivpn-agent-cli v2.2.1 и запуск $0 триала (90 мин / 1 GiB)
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o yivpn-agent.mjs
node yivpn-agent.mjs connect --auto-trial --port 10808

# Подключение к Claude Code или Cursor в качестве stdio MCP-сервера
npx -y github:yivpn-official/yivpn-agent-cli mcp
```

```json
{
  "mcpServers": {
    "yivpn-desktop": {
      "url": "http://127.0.0.1:38419/mcp",
      "headers": {
        "Authorization": "Bearer ${YIVPN_MCP_TOKEN}"
      }
    }
  }
}
```

## Quick FAQ

**Q: Чем MCP VPN отличается от обычного CLI-клиента VPN?**

Классический CLI требует от человека вручную подбирать узел и переписывать конфиги после ошибки соединения. MCP VPN предоставляет ИИ-агенту структурированный JSON-RPC интерфейс для диагностики маршрута, переключения протоколов, предпросмотра диффов (preview_routing_rules) и мгновенного отката изменений (rollback_routing_rules).

**Q: Как Режим A (yivpn-agent-cli) защищает удалённый сервер от потери SSH при запуске?**

Демон yivpn-agent-cli v2.2.1 поднимает локальный SOCKS5/HTTP-порт 127.0.0.1:10808 вместо перехвата системной таблицы маршрутизации и использует механизм autoRestoreWatchdog, который автоматически восстанавливает исходные параметры сети при обрыве управляющего процесса.

**Q: Зачем в apply_routing_rules используется параметр policyVersion?**

Оптимистичная блокировка policyVersion предотвращает перезапись правил, если к локальному MCP-серверу 127.0.0.1:38419 одновременно обращаются два агента или окна IDE. Если проверка связности после применения правил не проходит, ядро автоматически откатывает снимок.

**Q: Сколько стоит доступ и как работает бесплатная ежедневная квота?**

В десктопном YiVPN v1.0.14 ежедневно доступны 90 активных бесплатных минут без регистрации и карты (сброс в 19:00 MSK / 16:00 UTC, пауза при отключении), а в CLI-режиме — $0 триал на 90 мин / 1 GiB. Тариф YiPro стоит $2.99/мес ($6.99/квартал, $21.99/год) на 3 одновременных устройства; выделенный резидентский IP доступен от $4.29/мес.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Что такое MCP VPN и безголовый API: автоматическая сеть для ИИ-агентов без ручной настройки](https://yivpn.net/ru/guides/mcp-vpn-ai-agents/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
