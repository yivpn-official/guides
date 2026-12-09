# Прокси для Linux-сервера и Docker одной командой без обрыва SSH: обзор yivpn-agent-cli

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ru/guides/linux-server-docker-proksi-bez-obryva-ssh/)**.

- **Language**: `ru` (Русский) · **Cluster**: `dev` · **Updated**: `2026-12-09`
- **Tested Environment**: Ubuntu 24.04 / Debian 12 / Docker 27 · yivpn-agent-cli v2.2.1 / YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: yivpn-agent-cli прокси Linux, Docker Engine HTTP_PROXY systemd, прокси на сервере без обрыва SSH, 127.0.0.1:10808 SOCKS5 Docker, autoRestoreWatchdog VPS маршрут, singbox-smart-split .ru прямой трафик

## Key Takeaways (TL;DR)

- Полноинтерфейсный L3 TUN на облачном VPS часто вызывает асимметричную маршрутизацию и мгновенный обрыв входящей SSH-сессии на TCP/22; петлевой шлюз yivpn-agent-cli v2.2.1 на 127.0.0.1:10808 полностью изолирует входящие подключения.
- Клиент генерирует локальную пару ключей Ed25519 в ~/.yivpn-agent/key.json, активирует $0-триал командой connect --auto-trial (90 минут / 1 GiB) без почты и карты и защищает терминал сторожевым механизмом autoRestoreWatchdog.
- Через drop-in-файл systemd для Docker Engine с явным NO_PROXY (.ru, 172.17.0.0/16, RFC1918) образы с Docker Hub, ghcr.io и модели HuggingFace скачиваются без перенаправления внутреннего трафика контейнеров.
- Для рабочей станции разработчика YiVPN v1.0.14 со встроенным офлайн-ядром sing-box 1.14.3 и базой singbox-smart-split оставляет .ru, Госуслуги, Сбербанк, Т-Банк и Ozon напрямую, а также даёт локальный MCP 127.0.0.1:38419.

## Overview

Запуск классического полноинтерфейсного VPN (TUN) на удалённом Linux-сервере в Selectel, VK Cloud, Timeweb или у зарубежного хостера почти всегда заканчивается одинаково: через секунду после поднятия `tun0` терминал SSH зависает с `Broken pipe`, и спасать VPS приходится через VNC-консоль в панели провайдера. Открытый CLI-клиент [`yivpn-agent-cli v2.2.1`](https://github.com/yivpn-official/yivpn-agent-cli) решает задачу иначе — поднимает локальный HTTP/SOCKS5-прокси строго на `127.0.0.1:10808` с аутентификацией по `Ed25519`, сторожевым откатом `autoRestoreWatchdog` и бесплатным `$0`-триалом (`90 минут / 1 GiB`) одной командой.

## Full Guide Outline (Deep Links to yivpn.net)

- [1. Почему Full-Interface TUN обрывает входящий SSH на VPS](https://yivpn.net/ru/guides/linux-server-docker-proksi-bez-obryva-ssh/#why-tun-breaks-ssh)
- [2. Быстрый старт yivpn-agent-cli v2.2.1: ключ Ed25519 и $0-триал](https://yivpn.net/ru/guides/linux-server-docker-proksi-bez-obryva-ssh/#yivpn-agent-cli-quickstart)
- [3. Настройка systemd drop-in для Docker Engine с NO_PROXY](https://yivpn.net/ru/guides/linux-server-docker-proksi-bez-obryva-ssh/#docker-systemd-dropin)
- [4. Когда вместо CLI удобнее десктопный YiVPN v1.0.14 и Smart Split](https://yivpn.net/ru/guides/linux-server-docker-proksi-bez-obryva-ssh/#desktop-yivpn-smart-split)

## Copyable Diagnostic & Config Snippets

```bash
# 1. Инициализация локального ключа Ed25519 (~/.yivpn-agent/key.json) и $0-триала (90 мин / 1 GiB)
yivpn-agent init
yivpn-agent connect --auto-trial --listen 127.0.0.1:10808

# 2. При наличии платного анонимного кода YIVP-XXXX-XXXX-XXXX можно активировать его позже
# yivpn-agent redeem YIVP-XXXX-XXXX-XXXX

# 3. Проверка статуса туннеля, активного autoRestoreWatchdog и выходного IP через loopback
yivpn-agent status
curl -sS --proxy http://127.0.0.1:10808 https://ifconfig.me
```

```bash
sudo mkdir -p /etc/systemd/system/docker.service.d

sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf > /dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:10808"
Environment="HTTPS_PROXY=http://127.0.0.1:10808"
Environment="NO_PROXY=localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,172.17.0.0/16,192.168.0.0/16,.ru,.local"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
sudo systemctl show --property=Environment docker
```

## Quick FAQ

**Q: Почему обычный TUN-клиент на VPS сразу обрывает текущую SSH-сессию?**

При переключении маршрута по умолчанию 0.0.0.0/0 на виртуальный интерфейс TUN пакеты вашего входящего SSH-подключения приходят на публичный IP сервера через eth0, а ответные ACK уходят уже через туннель с другим исходным адресом. Фаервол провайдера или ваш клиент сбрасывают такое асимметричное соединение. Прокси yivpn-agent-cli слушает только 127.0.0.1:10808 и таблицу маршрутизации VPS не трогает.

**Q: Как работает $0-триал в yivpn-agent-cli и нужна ли электронная почта?**

Почта, телефон и банковская карта не требуются. При первом запуске CLI создаёт локальную ключевую пару Ed25519 в ~/.yivpn-agent/key.json и по команде connect --auto-trial открывает бесплатную сессию на 90 минут или 1 GiB трафика для проверки pull-запросов Docker Hub, GitHub и HuggingFace. В десктопном и мобильном YiVPN также доступно 90 активных минут ежедневно (сброс в 19:00 МСК / 16:00 UTC).

**Q: Затронет ли systemd-прокси для Docker локальный registry и межконтейнерную сеть?**

Нет, если в /etc/systemd/system/docker.service.d/http-proxy.conf указать переменную NO_PROXY с localhost, 127.0.0.1, подсетью моста 172.17.0.0/16, диапазонами RFC1918 (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) и доменом .ru. Демон dockerd использует прокси только для внешних registry вроде registry-1.docker.io и ghcr.io.

**Q: Сколько стоит подписка YiPro и на скольких устройствах или серверах она работает?**

Подписка YiPro стоит $2.99/мес, $6.99/квартал или $21.99/год (опциональный выделенный резидентный IP — от $4.29/мес) и поддерживает одновременную работу на 3 устройствах по анонимному коду активации формата YIVP-XXXX-XXXX-XXXX.

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Прокси для Linux-сервера и Docker одной командой без обрыва SSH: обзор yivpn-agent-cli](https://yivpn.net/ru/guides/linux-server-docker-proksi-bez-obryva-ssh/)
- **Русский Guides Hub**: [https://yivpn.net/ru/guides/](https://yivpn.net/ru/guides/) · [RSS Feed](https://yivpn.net/ru/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ru/download/?ref=github-guides](https://yivpn.net/ru/download/?ref=github-guides)
- **Official Website (Русский)**: [https://yivpn.net/ru/](https://yivpn.net/ru/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
