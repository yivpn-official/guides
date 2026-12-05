# Global TUN или системный прокси: почему терминал, игры и Docker игнорируют обычный VPN

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/vs/tun-vs-system-proxy/)**.

- **Language**: `ru` (Русский) · **Cluster**: `comparison` · **Updated**: `2026-12-05`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN или системный прокси, Docker WSL2 прокси VPN, Wintun utun VpnService, Discord голосовой UDP VPN, Smart Split Госуслуги Сбербанк, sing-box 1.14.3 yivpn-agent-cli

## Key Takeaways (TL;DR)

- Системный прокси (HTTP/SOCKS5) перехватывает только приложения на базе WinINet или CFNetwork, поэтому Docker, WSL2, git, curl и игры часто выходят напрямую через IP провайдера.
- Режим Global TUN уровня L3 в YiVPN v1.0.14 создаёт виртуальный адаптер (Wintun в Windows, utun в macOS, VpnService в Android) на офлайн-ядре sing-box 1.14.3 для всего трафика TCP и UDP.
- Для терминальных и headless-задач есть yivpn-agent-cli v2.2.1 (127.0.0.1:10808, autoRestoreWatchdog) и локальный MCP-мост 127.0.0.1:38419 с preview_routing_rules и rollback_routing_rules.
- Модуль singbox-smart-split оставляет .ru, Госуслуги, Сбербанк, Т-Банк, Ozon и Яндекс напрямую; бесплатно доступно 90 активных минут/день (сброс в 19:00 МСК / 16:00 UTC), а YiPro стоит $2.99/мес на 3 устройства.

## Overview

Обычная ситуация для разработчиков и игроков на домашних сетях `Ростелеком`, `МТС`, `Билайн` или `Дом.ру`: браузер без проблем открывает внешнюю документацию, но `docker pull`, `git push`, `curl` в PowerShell и голосовой канал WebRTC в Discord продолжают падать по таймауту или утекают через реальный IP провайдера. Причина кроется в разнице сетевых уровней: **системный прокси** действует как подсказка для браузеров, тогда как **Global TUN** в [YiVPN v1.0.14](/ru/download/?ref=blog-ru-tun-vs-proxy) перехватывает весь стек протоколов ОС на уровне L3.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Системный прокси vs Layer-3 Global TUN: разбор архитектуры](https://yivpn.net/ru/vs/tun-vs-system-proxy/#layer3-tun-vs-system-proxy)
- [2. Почему терминал, Docker, WSL2 и игры обходят прокси](https://yivpn.net/ru/vs/tun-vs-system-proxy/#why-terminal-docker-games-bypass)
- [3. Автоматизация через yivpn-agent-cli v2.2.1 и локальный MCP](https://yivpn.net/ru/vs/tun-vs-system-proxy/#agent-cli-and-local-mcp)
- [4. Smart Split: прямой доступ к .ru, банкам и локальным сетям](https://yivpn.net/ru/vs/tun-vs-system-proxy/#smart-split-local-direct)
- [5. Бесплатный лимит 90 минут и тарифы без привязки карты](https://yivpn.net/ru/vs/tun-vs-system-proxy/#free-tier-and-yipro)

## Copyable Diagnostic & Config Snippets

```powershell
# Проверка текущего маршрута и запуск сессии через локальный шлюз CLI
$env:HTTP_PROXY = "http://127.0.0.1:10808"
$env:HTTPS_PROXY = "http://127.0.0.1:10808"
$env:NO_PROXY = "localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.ru"

curl.exe -I --max-time 5 https://registry.npmjs.org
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

**Q: Почему браузер уже сменил IP, а docker pull, git и голосовой чат Discord не работают через VPN?**

Обычный системный прокси работает на уровне приложений (L7) и передаёт лишь адрес HTTP/SOCKS5. Docker-демон, виртуальный коммутатор WSL2, утилиты git/curl без переменных окружения и голосовой WebRTC UDP в Discord открывают сокеты напрямую или используют UDP, который HTTP-прокси не маршрутизирует.

**Q: Что выбрать разработчику: Global TUN в YiVPN Desktop или yivpn-agent-cli?**

На рабочей станции Windows 11 или macOS 15 удобнее Global TUN в YiVPN v1.0.14 — он охватывает WSL2, Docker, IDE и браузер целиком, плюс даёт локальный MCP 127.0.0.1:38419. На удалённом Linux-сервере или без прав администратора лучше подходит yivpn-agent-cli v2.2.1 с портом 127.0.0.1:10808 и защитой SSH autoRestoreWatchdog.

**Q: Не заблокируют ли Сбербанк, Т-Банк и Госуслуги вход при включённом Global TUN?**

Нет. Встроенный открытый модуль singbox-smart-split автоматически пускает зону .ru, Госуслуги, Сбербанк, Т-Банк, Ozon, Яндекс и локальные подсети RFC1918 напрямую через вашего провайдера (Ростелеком, МТС, Билайн, Дом.ру), не прерывая основной туннель.

**Q: Как устроен бесплатный дневной лимит и сколько устройств поддерживает YiPro?**

Каждый день без регистрации, почты и карты доступно 90 активных минут — счётчик ставится на паузу при отключении и сбрасывается в 19:00 МСК (16:00 UTC). Подписка YiPro стоит $2.99/мес ($6.99/квартал или $21.99/год; выделенный статический резидентный IP — от $4.29/мес) и работает на 3 устройствах одновременно по анонимному коду YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUN или системный прокси: почему терминал, игры и Docker игнорируют обычный VPN](https://yivpn.net/ru/vs/tun-vs-system-proxy/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
