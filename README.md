# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**145 published guides**, last synced `2026-12-03`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **10** | [跨境电商网络防关联指南：共享节点 vs 独享固定 IP 在 Amazon 与 TikTok Shop 中怎么选？](./guides/zh/cross-border-ecommerce-ip-isolation.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **7** | [中華電信 HiNet、香港寬頻 HKBN／網上行晚高峰連海外慢？Hysteria2 抗丟包實測](./guides/zh-tw/hinet-hkbn-peak-hour-packet-loss-hysteria2.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **9** | [YiVPN vs Proton VPN Free (2026): 90 Daily Low-Latency Minutes vs Unlimited Free Servers](./guides/en/proton-vpn-free.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **7** | [Настройка прокси и локального MCP для Cursor, Claude Code и Codex в терминале Windows, macOS и Linux](./guides/ru/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **7** | [夜間帯のマンション光回線・モバイル5Gの「パケ詰まり」対策：Hysteria2とWireGuardの実測比較](./guides/ja/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **7** | [YiVPN vs Proton VPN 무료 버전 비교 (2026): 매일 90분 저지연 도쿄 연결 vs 혼잡한 무료 서버](./guides/ko/proton-vpn-free.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **7** | [Trabajo remoto desde México, Colombia y Argentina hacia EE. UU.: evitar microcortes en Telmex, Izzi y Claro](./guides/es/trabajo-remoto-latam-eeuu-estabilidad-hysteria2.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **7** | [Télétravail et frontaliers au Luxembourg (POST, Tango, Orange LU) : VPN rapide sans bloquer LuxTrust](./guides/fr/luxembourg-teletravail-luxtrust-smart-split.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **7** | [Claude Code, Cursor & Codex hinter Proxy und Global TUN: Lokales MCP- & CLI-Setup für Entwickler](./guides/de/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **7** | [Wi-Fi público seguro em aeroportos (Guarulhos, Congonhas, Lisboa), hotéis e cafés: guia contra roubo de sessão](./guides/pt/wifi-publico-seguro-aeroportos-hoteis-cafes.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **7** | [Global TUN vs Proxy di sistema: perché terminale, Docker, WSL2 e giochi ignorano la VPN tradizionale](./guides/it/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **7** | [VPN siteleri açılmadığında güvenli kurulum: Resmi GitHub Releases üzerinden SHA-256 doğrulamalı indirme](./guides/tr/github-uzerinden-guvenli-vpn-indirme-rehberi.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **7** | [حماية الخصوصية والعمل الهجين في البحرين على Batelco وZain مع بقاء BenefitPay مباشراً](./guides/ar/bahrain-benefitpay-hybrid-work-vpn.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **7** | [Proxy en lokale MCP instellen voor Claude Code, Cursor en Codex (Terminal & IDE handleiding)](./guides/nl/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **7** | [Global TUN jämfört med systemproxy: varför Docker, WSL2 och CLI-verktyg ignorerar vanlig VPN](./guides/sv/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **7** | [YiVPN vs. Mullvad VPN (2026): anonyme aktiveringskoder, $2.99/mnd og innebygd Smart Split sammenlignet](./guides/no/mullvad-vpn.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **7** | [YiVPN vs. Mullvad VPN (2026): anonym aktiveringskode, $2.99/md. og Smart Split sammenlignet](./guides/da/mullvad-vpn.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **7** | [Global TUN έναντι Proxy συστήματος: γιατί το Docker, τα παιχνίδια και οι κλήσεις φωνής αγνοούν το απλό VPN](./guides/el/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **7** | [تفاوت حالت Global TUN با پروکسی سیستم: چرا بازی‌ها، دیسکورد، Docker و ترمینال از VPN عادی عبور نمی‌کنند؟](./guides/fa/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **7** | [Global TUN və Sistem Proksisi fərqi: niyə oyunlar, Docker və terminal adi VPN-i görmür?](./guides/az/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
