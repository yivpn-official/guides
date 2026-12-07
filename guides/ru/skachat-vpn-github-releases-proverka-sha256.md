# Автономная установка YiVPN с GitHub Releases и проверка SHA-256 при медленной загрузке сайтов

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/guides/skachat-vpn-github-releases-proverka-sha256/)**.

- **Language**: `ru` (Русский) · **Cluster**: `dev` · **Updated**: `2026-12-07`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: скачать YiVPN GitHub Releases, проверка SHA-256 установщика VPN, офлайн-установка sing-box 1.14.3, YiVPN v1.0.14 контрольные суммы, SmartScreen проверка подписи, yivpn-agent-cli v2.2.1

## Key Takeaways (TL;DR)

- Клиент YiVPN v1.0.14 распространяется по двум официальным каналам — с сайта и через GitHub Releases — и полностью укомплектован встроенным ядром sing-box 1.14.3 без докачки бинарников при первом запуске.
- Перед запуском .msi, .zip, .dmg или .apk рекомендуется сверить контрольную сумму SHA-256 встроенной утилитой системы (Get-FileHash, shasum или sha256sum) с эталонной таблицей релиза v1.0.14.
- Предупреждение Windows SmartScreen при установке новой сборки безопасно обходится через «Подробнее» -> «Выполнить в любом случае» только после точного совпадения хеша SHA-256.
- Встроенный Smart Split оставляет домены .ru, Госуслуги, Сбербанк, Т-Банк и Ozon на прямом маршруте, а бесплатный режим даёт 90 активных минут в сутки без регистрации (сброс в 19:00 МСК / 16:00 UTC); YiPro за $2.99/мес поддерживает 3 устройства.

## Overview

Если основной веб-сайт загружается с перебоями или провайдер ограничивает доступ к привычным страницам загрузки, самый надёжный способ получить чистый клиент — скачать автономный пакет **YiVPN v1.0.14** напрямую с [официального зеркала загрузки](/ru/download/?ref=blog-ru-github-sha256) или из публичного репозитория [GitHub Releases (`yivpn-official/yivpn`)](https://github.com/yivpn-official/yivpn/releases/tag/v1.0.14) и сверить **SHA-256**. Внутри каждого установщика уже упаковано 100% офлайн-ядро **`sing-box 1.14.3`**, поэтому при первом запуске программе не требуется докачивать исполняемые файлы или наборы правил из сети.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Два официальных канала дистрибуции и защита от тупика первого запуска](https://yivpn.net/ru/guides/skachat-vpn-github-releases-proverka-sha256/#dual-channel-offline-core)
- [2. Эталонная таблица контрольных сумм SHA-256 для YiVPN v1.0.14](https://yivpn.net/ru/guides/skachat-vpn-github-releases-proverka-sha256/#sha256-reference-table)
- [3. Команды проверки SHA-256 на Windows, macOS и Linux](https://yivpn.net/ru/guides/skachat-vpn-github-releases-proverka-sha256/#verify-commands-os)
- [4. Windows SmartScreen и первый запуск со Smart Split](https://yivpn.net/ru/guides/skachat-vpn-github-releases-proverka-sha256/#smartscreen-and-smart-split)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows (PowerShell): проверка .msi или portable .zip
Get-FileHash .\YIVPN_1.0.14_x64.msi -Algorithm SHA256
Get-FileHash .\YIVPN_1.0.14_x64_portable.zip -Algorithm SHA256
```

```bash
# macOS (Terminal): проверка универсального .dmg
shasum -a 256 ~/Downloads/YIVPN_1.0.14_universal.dmg

# Linux / Termux / WSL: проверка Android .apk или архива
sha256sum ~/Downloads/YIVPN-Android-1.0.14-arm64-v8a.apk
```

## Quick FAQ

**Q: Почему важно, что в YiVPN v1.0.14 ядро sing-box 1.14.3 встроено полностью офлайн?**

Многие оболочки загружают ядро прокси или базы правил geosite/geoip с удалённых CDN только после первого запуска. Если внешний канал работает нестабильно, такой установщик попадает в тупик. В YiVPN v1.0.14 ядро sing-box 1.14.3 и базовые правила Smart Split уже упакованы в локальный инсталлятор.

**Q: Безопасно ли нажимать «Выполнить в любом случае» в Windows SmartScreen?**

Да, если вы скачали файл строго с официальной страницы загрузки или из репозитория github.com/yivpn-official/yivpn и предварительно убедились, что результат Get-FileHash -Algorithm SHA256 посимвольно совпадает с эталонным хешем релиза v1.0.14.

**Q: Как работает бесплатная квота и чем отличается подписка YiPro?**

Сразу после установки доступны 90 активных минут в сутки без почты, аккаунта и банковской карты; счётчик ставится на паузу при отключении туннеля и обновляется каждый день в 19:00 МСК (16:00 UTC). Подписка YiPro ($2.99/мес, $6.99/квартал или $21.99/год) снимает лимит времени сразу для 3 устройств одновременно по коду YIVP-XXXX-XXXX-XXXX.

**Q: Можно ли автоматизировать запуск и маршрутизацию YiVPN из терминала?**

Да. Для разработчиков и AI-агентов доступен пакет yivpn-agent-cli v2.2.1 (Режим A на 127.0.0.1:10808 с autoRestoreWatchdog и Режим B через локальный MCP-сервер 127.0.0.1:38419 с токеном YIVPN_MCP_TOKEN).

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Автономная установка YiVPN с GitHub Releases и проверка SHA-256 при медленной загрузке сайтов](https://yivpn.net/ru/guides/skachat-vpn-github-releases-proverka-sha256/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
