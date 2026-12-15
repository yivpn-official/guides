# Настройка sing-box 1.14.3: современные правила route и dns для прямого обхода .ru и защиты от утечек

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/)**.

- **Language**: `ru` (Русский) · **Cluster**: `dev` · **Updated**: `2026-12-15`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: настройка sing-box 1.14.3, правила route dns sing-box, singbox-smart-split, обход .ru напрямую VPN, защита от утечек DNS sing-box, YiVPN v1.0.14

## Key Takeaways (TL;DR)

- В sing-box 1.12–1.14.3 устаревший outbound с type: dns и legacy-фильтры удалены: перехват запросов и инспекция протоколов теперь выполняются через action: sniff и action: hijack-dns в блоке route.rules.
- Разделение DNS без утечек строится на привязке локальных доменов (.ru, .рф, Госуслуги, Сбербанк, Т-Банк, Ozon, Яндекс) к прямому резолверу direct, тогда как остальные DNS-запросы уходят через зашифрованный туннель.
- Готовая база правил singbox-smart-split доступна в открытом репозитории и уже встроена в 100% офлайн-ядро sing-box 1.14.3 клиента YiVPN v1.0.14 для Windows, macOS и Android.
- Проверить стабильность правил на сетях Ростелекома, МТС, Билайна и МегаФона можно бесплатно: 90 активных минут ежедневно (сброс в 19:00 MSK / 16:00 UTC), а подписка YiPro за $2.99/мес работает на 3 устройствах одновременно.

## Overview

При обновлении маршрутизатора или десктопного клиента на **`sing-box 1.14.3`** старые конфигурации с `outbound: { "type": "dns" }` и флагами `sniff` внутри `inbounds` больше не проходят валидацию. В современной схеме все проверки выполняются через **rule actions** в блоке `route.rules`, а разделение DNS вынесено в `dns.servers` и `dns.rules`. На базе открытых правил **[singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** это позволяет оставлять `.ru`, **Госуслуги**, **Сбербанк**, **Т-Банк**, **Ozon** и **Яндекс** в прямом канале (`direct`) без утечки зарубежных DNS-запросов к провайдеру.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Что изменилось в маршрутизации sing-box 1.12–1.14.3 вместо outbound DNS](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/#why-legacy-dns-removed)
- [2. Таблица маршрутов route.rules и dns.rules для .ru и банков](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/#route-and-dns-table)
- [3. Рабочий шаблон JSON для sing-box 1.14.3 без утечек DNS](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/#singbox-json-template)
- [4. Открытый профиль singbox-smart-split и встроенное ядро YiVPN v1.0.14](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/#singbox-smart-split-and-yivpn)
- [5. Проверка утечек DNS, 90 минут бесплатно и тариф YiPro](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/#dns-leak-check-and-pricing)

## Copyable Diagnostic & Config Snippets

```json
{
  "dns": {
    "servers": [
      { "tag": "dns-proxy", "address": "https://1.1.1.1/dns-query", "detour": "proxy" },
      { "tag": "dns-direct", "address": "local", "detour": "direct" }
    ],
    "rules": [
      { "outbound": "any", "server": "dns-direct" },
      { "domain_suffix": [".ru", ".xn--p1ai"], "server": "dns-direct" },
      { "rule_set": ["geosite-ru"], "server": "dns-direct" }
    ],
    "final": "dns-proxy",
    "strategy": "ipv4_only"
  },
  "route": {
    "auto_detect_interface": true,
    "final": "proxy",
    "rules": [
      { "action": "sniff" },
      { "protocol": "dns", "action": "hijack-dns" },
      { "ip_is_private": true, "outbound": "direct" },
      { "domain_suffix": [".ru", ".xn--p1ai"], "outbound": "direct" },
      { "rule_set": ["geosite-ru", "geoip-ru"], "outbound": "direct" }
    ]
  }
}
```

```powershell
# 1. Проверка зарубежного маршрута (должен отображаться IP узла VPN)
curl.exe -s https://api.ipify.org

# 2. Проверка прямого отклика на Госуслуги и Яндекс (низкая задержка, без петли)
curl.exe -o NUL -s -w "gosuslugi.ru -> HTTP %{http_code}, time %{time_total}s\n" https://www.gosuslugi.ru
curl.exe -o NUL -s -w "ya.ru -> HTTP %{http_code}, time %{time_total}s\n" https://ya.ru
```

## Quick FAQ

**Q: Почему старый конфиг с outbound type dns перестал запускаться в sing-box 1.14.3?**

Начиная с ветки sing-box 1.11–1.12+, разработчики перевели перехват DNS и определение протокола из аутбаундов и inbound-флагов в rule actions внутри route.rules. В sing-box 1.14.3 вместо outbound с типом dns необходимо использовать правило action: hijack-dns и action: sniff.

**Q: Как исключить утечку DNS, если домены .ru и банки идут напрямую (direct)?**

Правило dns.rules должно срабатывать синхронно с route.rules: только домены из белого списка РФ (geosite-ru, gosuslugi.ru, sberbank.ru, tbank.ru, ozon.ru, yandex.ru) направляются на локальный резолвер провайдера с тегом direct, а все прочие домены резолвятся строго на сервере туннеля.

**Q: Можно ли использовать готовые правила вместо ручной правки JSON на каждом устройстве?**

Да. В клиенте YiVPN v1.0.14 профиль Smart Split на базе открытого репозитория singbox-smart-split уже встроен во встроенное офлайн-ядро sing-box 1.14.3. Достаточно включить Global TUN — обновление наборов правил .srs происходит без ручного копирования конфигов.

**Q: Сколько устройств поддерживает YiPro и как работает ежедневный бесплатный лимит?**

Бесплатно доступны 90 активных минут в сутки без регистрации и карты — таймер ставится на паузу при отключении и сбрасывается в 19:00 MSK (16:00 UTC). Подписка YiPro стоит $2.99/мес ($6.99/квартал или $21.99/год) и поддерживает до 3 устройств одновременно.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Настройка sing-box 1.14.3: современные правила route и dns для прямого обхода .ru и защиты от утечек](https://yivpn.net/ru/guides/nastroika-singbox-pravila-marshrutizacii-ru/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
