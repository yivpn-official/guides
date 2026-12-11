# Ежедневный бесплатный лимит 90 минут и вход по коду активации: как пользоваться без зарубежной карты

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/)**.

- **Language**: `ru` (Русский) · **Cluster**: `crossborder` · **Updated**: `2026-12-11`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: бесплатный VPN 90 минут в день, VPN по коду активации без почты, VPN без зарубежной карты, YIVP код активации YiVPN, YiVPN Smart Split Госуслуги, Hysteria2 VLESS REALITY sing-box

## Key Takeaways (TL;DR)

- Бесплатный тариф YiVPN v1.0.14 даёт 90 активных минут каждый день без почты, телефона и привязки карты: таймер ставится на паузу при отключении и сбрасывается в 19:00 МСК (21:00 Алматы / 00:00 UTC+8).
- Для перехода на безлимитный YiPro ($2.99/мес, $6.99/квартал или $21.99/год) используется 16-символьный анонимный код активации YIVP-XXXX-XXXX-XXXX, который можно оплатить международной картой, через Alipay или передать через коллегу без раскрытия пароля и email.
- Один код активации YiPro поддерживает до 3 устройств одновременно (Windows, macOS, Android) с локальным офлайн-ядром sing-box 1.14.3, протоколами Hysteria2 и VLESS+REALITY поверх TCP/443.
- Встроенный профиль Smart Split (singbox-smart-split) сохраняет прямой маршрут для зоны .ru, Госуслуг, Сбербанка, Т-Банка, Ozon и Яндекса как на бесплатном тарифе, так и на YiPro.

## Overview

Чтобы начать работу с **YiVPN v1.0.14**, не требуется ни зарубежная банковская карта, ни регистрация по email: сразу после установки клиент предоставляет **90 активных минут ежедневно бесплатно**, причём таймер останавливается при отключении и сбрасывается в **19:00 МСК (21:00 Алматы / 00:00 UTC+8)**. Когда возникает необходимость в безлимитной работе на нескольких гаджетах, доступ активируется через 16-символьный анонимный код **`YIVP-XXXX-XXXX-XXXX`** — его удобно оплатить зарубежной картой, через Alipay или получить от коллеги без передачи учётных данных. В этом руководстве подробно разобраны механика суточного таймера, схема входа по коду на **3 устройствах одновременно** и работа раздельной маршрутизации **Smart Split**.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Как работает бесплатный лимит 90 минут в день без регистрации](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/#daily-90-minute-free-tier)
- [2. Анонимный код активации YIVP-XXXX-XXXX-XXXX и покупка без зарубежной карты](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/#activation-code-without-foreign-card)
- [3. Подключение до 3 устройств одновременно и управление сессиями](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/#three-concurrent-devices)
- [4. Офлайн-ядро sing-box 1.14.3, протоколы и Smart Split для .ru и банков](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/#singbox-protocols-and-smart-split)
- [5. Пошаговая проверка и активация кода в YiVPN v1.0.14](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/#activation-steps-and-verification)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Проверка внешнего узла для международного трафика
curl -s https://api.ipify.org

# 2. Проверка прямого отклика российского узла без двойного круга через VPN
curl -o /dev/null -s -w "gosuslugi -> HTTP %{http_code}, time %{time_total}s\n" https://www.gosuslugi.ru
```

## Quick FAQ

**Q: Нужно ли вводить email или привязывать банковскую карту для бесплатных 90 минут в день?**

Нет. Достаточно установить YiVPN v1.0.14 и нажать кнопку подключения: бесплатные 90 активных минут работают сразу без регистрации, почты, номера телефона и карты. Счётчик останавливается при отключении и автоматически обновляется каждый день в 19:00 МСК (21:00 Алматы / 00:00 UTC+8).

**Q: Как получить и активировать 16-символьный код YIVP-XXXX-XXXX-XXXX, если нет зарубежной карты?**

Код активации формата YIVP-XXXX-XXXX-XXXX можно приобрести зарубежной банковской картой, через Alipay либо попросить коллегу или друга за границей оформить заказ и переслать вам только сам код. Вводить чужую почту или делиться паролями не требуется.

**Q: На скольких устройствах одновременно работает одна подписка YiPro?**

Одна подписка YiPro ($2.99/мес, $6.99/квартал или $21.99/год; опциональный выделенный резидентский IP от $4.29/мес) рассчитана на 3 устройства одновременно — например, рабочий ноутбук, домашний компьютер и смартфон на Android.

**Q: Работает ли Smart Split для Госуслуг и российских банков на бесплатном тарифе?**

Да. Профиль раздельной маршрутизации singbox-smart-split встроен в офлайн-ядро sing-box 1.14.3 и действует одинаково на бесплатном лимите 90 минут и на YiPro: домены .ru, Госуслуги, Сбербанк, Т-Банк, Ozon и Яндекс идут напрямую через вашего провайдера.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Ежедневный бесплатный лимит 90 минут и вход по коду активации: как пользоваться без зарубежной карты](https://yivpn.net/ru/guides/vhod-po-kodu-aktivacii-i-besplatnyi-tarif/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
