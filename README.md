# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**345 published guides**, last synced `2026-12-25`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **20** | [年终开发者 yivpn-agent-cli v2.2.1 与桌面端本地 MCP (127.0.0.1:38419) 自动化实践指南](./guides/zh/year-end-agent-cli-mcp-automation-guide.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **17** | [YiVPN vs Windscribe（2026）：每日 90 分鐘與 10GB 免費額度、$2.99 月費、HiNet/HKBN 與 Smart Split 深度對比](./guides/zh-tw/windscribe-vpn.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **19** | [DNS, WebRTC, and IPv6 Leak Audit Guide for Split-Tunnel VPNs on Windows, macOS & Linux](./guides/en/dns-webrtc-ipv6-leak-audit-guide.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **17** | [YiVPN vs Windscribe (2026): 90 мин/день без почты vs 10 ГБ/мес, обход DPI и Smart Split для РФ](./guides/ru/windscribe-vpn.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **17** | [YiVPN vs Windscribe（2026）：毎日90分と10GB無料枠・月額$2.99・夜間パケ詰まり対策・PayPay直結を徹底比較](./guides/ja/windscribe-vpn.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **17** | [YiVPN vs Windscribe (2026): 매일 90분 vs 월 10GB 무료, 월 $2.99, KT·SKB·LGU+ 대응, 네이버·토스 자동 직결 비교](./guides/ko/windscribe-vpn.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **17** | [YiVPN vs Windscribe (2026): 90 min/día sin correo vs 10 GB/mes, Hysteria2 y Smart Split](./guides/es/windscribe-vpn.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **17** | [WireGuard et Tailscale Exit Node auto-hébergé vs YiVPN (2026) : coûts VPS, blocages UDP en TGV/hôtel et Smart Split Impots.gouv, Desjardins et TWINT](./guides/fr/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **17** | [WireGuard & Tailscale Exit Node self-hosted vs. YiVPN (2026): VPS-Kosten, ICE-WLAN-Sperren & Smart Split für fritz.box, Sparkasse und TWINT](./guides/de/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **17** | [WireGuard e Tailscale Exit Node em VPS vs YiVPN (2026): custos, bloqueios UDP e Smart Split](./guides/pt/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **17** | [YiVPN vs Windscribe nel 2026: 90 minuti gratis al giorno senza account vs 10 GB/mese, $2.99 vs Build-a-Plan e Smart Split per SPID, CIE, PagoPA e TWINT](./guides/it/windscribe-vpn.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **17** | [YiVPN vs Windscribe (2026): Günlük 90 Aktif Dakika, e-Devlet Smart Split ve Türkiye Ağ Dayanıklılığı Karşılaştırması](./guides/tr/windscribe-vpn.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **17** | [دليل أمان واي فاي الفنادق والمطارات في الخليج (DXB وDOH وRUH): بوابات الدخول وSmart Split وبروتوكولات الطوارئ](./guides/ar/year-end-gulf-travel-hotel-wifi-vpn-guide.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **17** | [Zelf-gehoste WireGuard en Tailscale Exit Node vs. YiVPN (2026): VPS-kosten, Schiphol/NS UDP-blokkades en Smart Split voor iDEAL, DigiD en itsme](./guides/nl/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **17** | [YiVPN vs Windscribe (2026): 90 min/dag utan e-post, SJ-tåg och Smart Split för Mobilt BankID](./guides/sv/windscribe-vpn.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **17** | [Egen WireGuard / Tailscale Exit Node vs YiVPN (2026): VPS-kostnad, Vy-tog og BankID Smart Split](./guides/no/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **17** | [YiVPN vs Windscribe (2026): 90 min/dag uden e-mail, DSB-tog og Smart Split til MitID og MobilePay](./guides/da/windscribe-vpn.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **17** | [Self-hosted WireGuard / Tailscale Exit Node vs YiVPN (2026): Κόστος VPS, περιορισμοί UDP και Smart Split για Gov.gr](./guides/el/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **17** | [آماده‌سازی پکیج آفلاین sing-box 1.14.3 برای سفر و شرایط اضطراری: تایید SHA-256 گیت‌هاب، پورتال هتل و Smart Split](./guides/fa/offline-singbox-travel-backup-github-verify-fa.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **17** | [İl sonu və qış səyahətlərində otel və hava limanı Wi-Fi təhlükəsizliyi: Captive Portal, Hysteria2 və banklar](./guides/az/year-end-travel-wifi-banking-security-az.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
