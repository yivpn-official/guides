# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**105 published guides**, last synced `2026-11-29`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **8** | [Pinterest、Figma、Behance、Dribbble 打不开或协作卡顿？设计师高速分流设置](./guides/zh/designer-figma-pinterest-acceleration.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **5** | [Global TUN 虛擬網卡 vs 系統代理：點解開咗 VPN 終端機、遊戲同語音仲係連唔上？](./guides/zh-tw/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **7** | [What Is an MCP VPN? Let Claude Code and AI Agents Manage Their Own Network](./guides/en/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **5** | [Умная маршрутизация Smart Split: как оставить Госуслуги, Сбербанк, Т-Банк, Ozon и Яндекс напрямую](./guides/ru/smart-split-gosuslugi-banki-napryamuyu.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **5** | [Global TUNモードとシステムプロキシの違い：WSL2・Docker・CLIツールがVPNを通らない原因と解決策](./guides/ja/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **5** | [Global TUN 가상 네트워크 카드 vs 시스템 프록시: 게임·디스코드 음성·Docker가 일반 VPN을 무시하는 이유](./guides/ko/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **5** | [Cómo configurar proxy y MCP local para Claude Code, Cursor y Codex en terminal e IDE](./guides/es/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **5** | [VPN en Suisse romande (Genève, Lausanne) : confidentialité, anti-tracking IA et RTS en accès direct](./guides/fr/suisse-romande-confidentialite-smart-split.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **5** | [VPN für die Schweiz (Swisscom, Sunrise, Salt): Schutz vor KI-Tracking & stabiles Smart-Split-Streaming](./guides/de/schweiz-datenschutz-streaming-smart-split.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **5** | [Como configurar proxy e MCP local para Claude Code, Cursor e Codex no terminal (Windows, Mac e Linux)](./guides/pt/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **5** | [Wi-Fi pubblico sicuro su Frecciarossa, Italo, aeroporti di Fiumicino/Malpensa e hotel: guida pratica](./guides/it/wifi-pubblico-sicuro-frecciarossa-aeroporti-hotel.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **5** | [VPN açıkken e-Devlet, mobil bankacılık (Garanti, İşCep, Ziraat) ve Trendyol’a doğrudan bağlanma: Smart Split](./guides/tr/edevlet-bankacilik-smart-split-ayarlari.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **5** | [حل مشكلة تقطيع الاتصال وفقدان الحزم (Packet Loss) على Omantel و Ooredoo عُمان عبر QUIC](./guides/ar/oman-omantel-packet-loss-quic-fix.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **5** | [AVG-vriendelijke VPN zonder account: hoe anonieme activatiecodes werken op maximaal 3 apparaten](./guides/nl/avg-privacy-vpn-zonder-account-activatiecode.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **5** | [YiVPN vs Mullvad VPN (2026): anonym aktiveringskod, $2.99/mån, Smart Split och daglig gratisnivå jämfört](./guides/sv/mullvad-vpn.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **5** | [Sett opp proxy og lokal MCP for Claude Code, Cursor og Codex i terminalen (Windows, macOS og Linux)](./guides/no/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **5** | [Opsætning af proxy og lokal MCP til Claude Code, Cursor og Codex i terminalen (Udviklerguide)](./guides/da/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **5** | [Ασφαλές δημόσιο Wi-Fi σε αεροδρόμια (Αθήνα, Λάρνακα), πλοία, ξενοδοχεία και καφέ](./guides/el/asfales-dimosio-wifi-aerodromia-ploia-xenodocheia.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **5** | [دسترسی پایدار برنامه‌نویسان به ChatGPT، Claude، Gemini، Docker Hub و GitHub بدون خطای تحریم IP](./guides/fa/stable-chatgpt-claude-github-access-developers.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **5** | [ChatGPT, Claude, Gemini və Cursor-u Azərbaycanda IP xətası olmadan stabil işlətmək qaydası](./guides/az/chatgpt-claude-cursor-azerbaycan-qurasdirma.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
