# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**325 published guides**, last synced `2026-12-23`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **19** | [2026元旦返乡 3 台设备并发 AI 编程实战：三网协议切换与 Smart Split 分流指南](./guides/zh/new-year-multi-device-ai-coding-stability-guide.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **16** | [港台跨年出國 Wi-Fi 與網銀排障指南：Captive Portal、SHA-256 核驗與 PayMe/LINE Pay 分流](./guides/zh-tw/year-end-travel-wifi-banking-error-troubleshooting.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **18** | [Year-End & New Year Travel VPN Playbook (2026): Captive Portals, Strict Firewalls & Banking Smart Split](./guides/en/year-end-hotel-airport-wifi-travel-vpn-playbook.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **16** | [Свой WireGuard и Tailscale Exit Node на VPS против YiVPN (2026): DPI, цена и Smart Split](./guides/ru/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **16** | [自作 WireGuard / Tailscale Exit Node vs YiVPN（2026）：コスト・UDP制限・Smart Split・MCP 徹底比較](./guides/ja/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **16** | [연말 해외여행 호텔·공항 Wi-Fi 보안 및 네이버·카카오·토스·은행 해외 IP 오류 해결 가이드](./guides/ko/year-end-travel-hotel-wifi-banking-fix-ko.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **16** | [WireGuard y Tailscale Exit Node en VPS vs YiVPN (2026): costes, UDP y Smart Split](./guides/es/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **16** | [YiVPN vs Windscribe en 2026 : 90 minutes gratuites par jour vs 10 Go/mois, $2.99 vs Build-a-Plan et Smart Split francophone](./guides/fr/windscribe-vpn.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **16** | [YiVPN vs. Windscribe im Vergleich (2026): 90 Gratis-Minuten täglich vs. 10-GB-Limit, $2.99 vs. Build-a-Plan & DACH Smart Split](./guides/de/windscribe-vpn.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **16** | [YiVPN vs Windscribe (2026): 90 min/dia vs 10 GB/mês, Hysteria2 na Claro/MEO/NOS e Smart Split](./guides/pt/windscribe-vpn.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **16** | [WireGuard e Tailscale Exit Node self-hosted vs YiVPN (2026): costi VPS, blocchi UDP in hotel e Smart Split per SPID, CIE, PagoPA e TWINT](./guides/it/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **16** | [VPN Açıkken e-Devlet, Ziraat, Garanti BBVA, İşCep ve Trendyol Oturum/IP Hataları ve DNS/WebRTC Sızıntı Giderme Rehberi](./guides/tr/edevlet-banking-error-dns-leak-fix-tr.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **16** | [إصلاح أخطاء تطبيقات البنوك والخدمات الحكومية الخليجية عند تشغيل VPN: فحص تسرب DNS/WebRTC وضبط Smart Split](./guides/ar/banking-gov-portal-error-codes-smart-split-fix.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **16** | [YiVPN vs Windscribe (2026): 90 min/dag zonder e-mail vs 10 GB/mnd, $2.99 vs Build-a-Plan & Benelux Smart Split](./guides/nl/windscribe-vpn.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **16** | [Självhostad WireGuard / Tailscale Exit Node vs YiVPN (2026): VPS-drift, UDP-spärrar och BankID Smart Split](./guides/sv/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **16** | [YiVPN vs Windscribe (2026): 90 min/dag uten e-post, hytte-5G og Smart Split for Vipps og BankID](./guides/no/windscribe-vpn.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **16** | [Selvhostet WireGuard / Tailscale Exit Node vs YiVPN (2026): VPS-drift, DSB-tog og MitID Smart Split](./guides/da/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **16** | [YiVPN vs Windscribe (2026): 90 λεπτά/ημέρα χωρίς email, Hysteria2 και Smart Split για Gov.gr και Taxisnet](./guides/el/windscribe-vpn.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **16** | [عیب‌یابی خطای درگاه شاپرک، همراه‌بانک، اسنپ و سامانه‌های .ir + تست نشت DNS و WebRTC](./guides/fa/banking-shaparak-dns-leak-troubleshooting-fa.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **16** | [VPN aktiv ikən ABB Mobile, Birbank, m10 və myGov xəta kodlarının aradan qaldırılması](./guides/az/abb-birbank-mygov-dns-leak-error-fix-az.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
