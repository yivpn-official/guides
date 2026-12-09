# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**205 published guides**, last synced `2026-12-09`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **13** | [iPhone / iPad 网络配置完整教程：外区 Apple ID 注册与 Shadowrocket / Stash / Karing 导入](./guides/zh/ios-shadowrocket-stash-setup-guide.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **10** | [Hysteria2 vs WireGuard vs VLESS+REALITY：海纜擠塞與流動 5G 環境下邊種協定最穩？](./guides/zh-tw/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **12** | [Digital Nomad VPN for Maldives Resorts & Cyprus Co-Working Wi-Fi: Captive Portals, Hysteria2 & Smart Split](./guides/en/maldives-cyprus-resort-wifi-nomad-vpn.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **10** | [Прокси для Linux-сервера и Docker одной командой без обрыва SSH: обзор yivpn-agent-cli](./guides/ru/linux-server-docker-proksi-bez-obryva-ssh.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **10** | [海外出張・旅行（中国・中東・東南アジア）の前に準備すべきVPN設定とオフラインインストーラー](./guides/ja/kaigai-shuccho-ryoko-vpn-junbi-guide.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **10** | [YiVPN vs Mullvad VPN (2026): 이메일 없는 활성화 코드, 월 $2.99 요금제, Smart Split 심층 비교](./guides/ko/mullvad-vpn.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **10** | [Hysteria2 vs WireGuard vs VLESS+REALITY: qué protocolo rinde mejor con pérdida de paquetes y 5G inestable](./guides/es/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **10** | [Configurer un proxy pour Claude Code, Cursor et Codex (Terminal, IDE et serveur MCP local)](./guides/fr/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **10** | [Grenzgänger & Homeoffice in Luxemburg (POST, Tango, Orange LU): Schnelles VPN ohne Bank-Sperren](./guides/de/luxemburg-grenzgaenger-homeoffice-vpn.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **10** | [Hysteria2 vs WireGuard vs VLESS+REALITY: qual protocolo funciona melhor em 4G/5G instável e Wi-Fi de hotel?](./guides/pt/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **10** | [YiVPN vs Mullvad VPN (2026): codice di attivazione anonimo, piano da $2.99/mese e Smart Split a confronto](./guides/it/mullvad-vpn.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **10** | [Hysteria2 vs WireGuard vs VLESS+REALITY: Paket Kaybı ve Hız Kısıtlamasında Hangi Protokol Daha İyi?](./guides/tr/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **10** | [الفرق بين وضع Global TUN ووكيل النظام: لماذا لا تعمل تطبيقات الصوت وسطر الأوامر مع الـ VPN العادي؟](./guides/ar/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **10** | [YiVPN vs. Proton VPN Free (2026): dagelijks 90 snelle minuten of overvolle gratis NL-servers?](./guides/nl/proton-vpn-free.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **10** | [Hemmanätverk med VPN påslaget: nå lokal NAS, Apple TV och nätverksskrivare utan avbrott](./guides/sv/hemmanaetverk-nas-skrivare-med-vpn.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **10** | [Hjemmekontor, offshore-rotasjon og utenlandsreise: sikker tilgang til skyservere, SSH og AI-verktøy](./guides/no/hjemmekontor-reise-sikker-ssh-vpn.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **10** | [Hjemmenetværk med VPN tændt: bevar lokal adgang til NAS, Sonos og netværksprintere](./guides/da/hjemmenetvaerk-nas-sonos-printer-med-vpn.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **10** | [Σταθερό δίκτυο για Tech & FinTech ομάδες στη Λεμεσό: προστασία συνεδρίας SSH/WebSocket και 3 συσκευές](./guides/el/lemesos-tech-fintech-stathero-vpn-5-syskeves.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **10** | [مقایسه YiVPN با Proton VPN Free (2026): روزانه ۹۰ دقیقه متصل و سریع در برابر سرورهای شلوغ](./guides/fa/proton-vpn-free.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **10** | [YiVPN vs Proton VPN Free (2026): gündəlik 90 dəqiqə sürətli giriş, yoxsa yüklənmiş pulsuz serverlər?](./guides/az/proton-vpn-free.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
