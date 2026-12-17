# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**285 published guides**, last synced `2026-12-17`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **17** | [跨年 AI 编程与多账号协作网络指南：标准 YiPro vs 独享住宅 IP 怎么选](./guides/zh/new-year-ai-coding-shared-vs-residential-ip-guide.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **14** | [什麼是 MCP VPN？讓 AI Agent 自動管理桌面與無頭伺服器網路路由](./guides/zh-tw/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **16** | [YiVPN vs Windscribe (2026): 90 Daily Free Minutes vs 10 GB Monthly Cap, Build-a-Plan & AI CLI](./guides/en/windscribe-vpn.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **14** | [Что такое MCP VPN и безголовый API: автоматическая сеть для ИИ-агентов без ручной настройки](./guides/ru/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **14** | [ブラウザのDNSリーク・WebRTCリークを確認して防ぐ方法：テレワーク環境のプライバシー診断](./guides/ja/dns-webrtc-leak-check-telework-privacy.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **14** | [Global TUN 사용 중 사내 인트라넷·가정용 NAS(Synology)·네트워크 프린터 연결이 안 될 때 우회 설정법](./guides/ko/lan-nas-printer-bypass-global-tun-ko.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **14** | [RGPD y cero registros: cómo usar VPN sin cuenta ni correo electrónico en hasta 3 dispositivos simultáneos](./guides/es/rgpd-cero-registros-sin-cuenta-5-dispositivos.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **14** | [YiVPN vs Mullvad VPN (2026) : code d’activation anonyme, tarif à 2,99 $/mois et routage intelligent](./guides/fr/mullvad-vpn.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **14** | [Was ist ein MCP-VPN? Wie KI-Agenten unter Linux, Windows & macOS ihr eigenes Routing steuern](./guides/de/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **14** | [O que é uma MCP VPN? Como agentes de IA gerenciam sua própria rede sem configuração manual](./guides/pt/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **14** | [Usare ChatGPT, Claude e strumenti IA in Smart Working evitando blocchi IP condivisi e leak DNS/WebRTC](./guides/it/strumenti-ia-smart-working-prevenire-leak-dns.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **14** | [ChatGPT, Claude ve Midjourney kullanırken IP kaynaklı erişim ve doğrulama hatalarını önleme rehberi](./guides/tr/chatgpt-claude-ip-hatasi-cozum-rehberi.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **14** | [كود التفعيل بدون بريد إلكتروني أو رقم هاتف: كيف تحمي خصوصيتك على 3 أجهزة متزامنة في الخليج؟](./guides/ar/no-email-account-code-multi-device-privacy.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **14** | [Bescherming tegen AI-datascraping, CGNAT-tracking en DNS/WebRTC-lekken bij Nederlandse providers](./guides/nl/dns-lek-cgnat-privacy-bescherming-nederland.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **14** | [Skydda dig mot AI-profilering, CGNAT-spårning och DNS/WebRTC-läckor i webbläsaren](./guides/sv/skydd-mot-dns-webrtc-laeckor-ai-spaarning.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **14** | [Slik sjekker og stopper du DNS- og WebRTC-lekkasjer i Chrome, Edge, Brave og Firefox](./guides/no/stopp-dns-og-webrtc-lekkasjer-nettleser.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **14** | [Beskyt dig mod DNS-lækager, WebRTC-eksponering og AI-datascraping i danske netværk](./guides/da/beskyttelse-mod-dns-webrtc-laekager-danmark.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **14** | [Διατήρηση πρόσβασης σε τοπικό NAS, Smart TV και εκτυπωτή LAN ενώ είναι ενεργό το Global TUN VPN](./guides/el/topiko-diktyo-nas-ektypotis-me-global-tun.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **14** | [کاهش پینگ و رفع مشکل وصل نشدن صدای Discord (RTC Connecting) روی اینترنت موبایل و فیبر با Global TUN](./guides/fa/discord-voice-gaming-ping-global-tun-fix.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **14** | [Rəsmi GitHub Releases üzərindən təhlükəsiz yükləmə və SHA-256 bütövlük yoxlaması (Windows, Mac, Android)](./guides/az/github-releases-yukleme-sha256-yoxlama.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
