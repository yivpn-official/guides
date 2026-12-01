# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**125 published guides**, last synced `2026-12-01`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **9** | [sing-box 1.14 智能分流规则实战：如何让国内网银与镜像直连、海外 AI 自动走代理](./guides/zh/singbox-smart-split-rules-tutorial.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **6** | [Claude 帳號點解成日被封（Account Disabled）？香港與台灣用戶 7 個網路自查清單](./guides/zh-tw/claude-account-ban-checklist-hk-tw.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **8** | [Fixing High Packet Loss on Gulf 5G & Fiber (Omantel, Zain KW, STC): Hysteria2 vs WireGuard](./guides/en/oman-kuwait-5g-packet-loss-hysteria2.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **6** | [Бесплатный VPN для ПК и Android без регистрации: 90 минут каждый день без привязки карты (2026)](./guides/ru/free-pc-vpn-no-signup.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **6** | [MCP VPNとは？AIエージェントが自律的にネットワーク経路とプロキシを制御する新しい仕組み](./guides/ja/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **6** | [카페·KTX·인천공항·호텔 공용 와이파이 보안 가이드: 패킷 감청과 세션 탈취 방지법](./guides/ko/ktx-airport-cafe-public-wifi-security.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **6** | [Global TUN vs Proxy del sistema: por qué la terminal, Docker y los juegos ignoran tu VPN normal](./guides/es/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **6** | [VPN au Québec et au Canada (Vidéotron, Bell, Fizz) : éviter le bridage FAI et protéger ses données Loi 25](./guides/fr/quebec-canada-bridage-fai-confidentialite.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **6** | [Kostenloses VPN für Windows & macOS ohne Anmeldung: 90 Minuten täglich im Praxistest (2026)](./guides/de/free-pc-vpn-no-signup.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **6** | [Global TUN vs Proxy do Sistema: por que jogos, chamadas de voz e terminal ignoram sua VPN comum?](./guides/pt/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **6** | [Configurare proxy e server MCP locale per Claude Code, Cursor e Codex nel terminale (Guida Sviluppatori)](./guides/it/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **6** | [Wattpad ve uluslararası içerik platformlarına bağlantı sorunları: PC ve mobil için hızlı çözüm adımları](./guides/tr/wattpad-erisim-ve-baglanti-sorunu-cozumu.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **6** | [تقليل البنق (Ping) واستقرار الألعاب السحابية على شبكات 5G في الكويت (Zain و STC و Ooredoo)](./guides/ar/kuwait-5g-gaming-ping-smart-route.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **6** | [VPN in België / Vlaanderen (Telenet, Proximus, Digi BE): itsme en KBC/Belfius direct houden met Smart Split](./guides/nl/vlaanderen-itsme-telenet-smart-split-vpn.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **6** | [Proxy och lokal MCP för Claude Code, Cursor och Codex: nätverksguide för svenska utvecklare](./guides/sv/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **6** | [Global TUN vs. systemproxy: hvorfor terminal, Docker og stemmesamtaler ignorerer vanlig VPN](./guides/no/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **6** | [Global TUN vs. systemproxy: hvorfor Docker, WSL2 og kommandolinjen ignorerer almindelig VPN](./guides/da/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **6** | [Ρύθμιση proxy και τοπικού MCP για Claude Code, Cursor και Codex στο τερματικό (Οδηγός Developers)](./guides/el/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **6** | [تنظیم پروکسی ترمینال و سرور محلی MCP برای Cursor، Claude Code و Codex در ویندوز و لینوکس](./guides/fa/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **6** | [Proqramçılar üçün Claude Code, Cursor və Codex terminal proksi və yerli MCP tənzimləməsi](./guides/az/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
