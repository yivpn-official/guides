# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**265 published guides**, last synced `2026-12-15`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **16** | [寒假与元旦留学生返乡/出境双场景指南：学术不断连、微信与 12306 直连](./guides/zh/winter-break-overseas-study-return-china-vpn-guide.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **13** | [港台跨境電商與遠端工作 IP 衛生指南：Shopify、Amazon 與廣告帳戶穩態管理](./guides/zh-tw/ecommerce-remote-work-ip-hygiene-guide.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **15** | [YiVPN vs Mullvad VPN (2026): Honest Comparison for Privacy, Speed & AI Workflows](./guides/en/mullvad-vpn.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **13** | [Настройка sing-box 1.14.3: современные правила route и dns для прямого обхода .ru и защиты от утечек](./guides/ru/nastroika-singbox-pravila-marshrutizacii-ru.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **13** | [テレワークで Global TUN 有効時も社内 LAN・Synology NAS・プリンターへ直結する設定ガイド](./guides/ja/local-lan-nas-printer-access-global-tun.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **13** | [이메일·휴대폰 인증 없는 16자리 활성화 코드 로그인과 최대 3대 기기 프라이버시 가이드](./guides/ko/no-email-activation-code-5-devices-privacy.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **13** | [Proxy para servidores Linux y contenedores Docker en un solo comando sin cortar SSH con yivpn-agent-cli](./guides/es/proxy-linux-docker-sin-cortar-ssh-agent-cli.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **13** | [Hysteria2 vs WireGuard vs VLESS+REALITY : quel protocole choisir sur réseau instable ?](./guides/fr/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **13** | [YiVPN vs. Proton VPN Free (2026): Was lohnt sich in Deutschland & der Schweiz?](./guides/de/proton-vpn-free.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **13** | [LGPD (Brasil) e RGPD (Portugal): como funciona na prática uma VPN Zero-Logs sem cadastro de e-mail](./guides/pt/lgpd-rgpd-vpn-zero-logs-arquitetura.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **13** | [Smart Working e Global TUN: come non perdere NAS, stampante LAN e mDNS .local](./guides/it/rete-locale-nas-stampante-con-global-tun.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **13** | [16 Haneli Aktivasyon Kodu ile Kayıtsız VPN Kullanımı: 3 Cihaz, Smart Split ve Güvenlik](./guides/tr/aktivasyon-kodu-ile-kayitsiz-vpn-kullanimi.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **13** | [مقارنة تقنية: Hysteria2 مقابل WireGuard مقابل VLESS+REALITY على ألياف و5G الخليج](./guides/ar/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **13** | [Wat is een MCP VPN? Zo beheren AI-agents zelf hun netwerkverkeer](./guides/nl/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **13** | [Distansarbete på utlandsresa och vintersemester: säker VPN för GitHub, molntjänster och AI-verktyg](./guides/sv/distansarbete-utlandsresa-saeker-vpn.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **13** | [GDPR og personvern uten brukerkonto: slik beskytter en 16-tegns aktiveringskode opptil 3 enheter](./guides/no/gdpr-uten-konto-aktiveringskode-5-enheter.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **13** | [Fjernarbejde på forretningsrejse og ferie i udlandet: sikker krypteret adgang til GitHub, cloud-SSH og AI-værktøjer](./guides/da/fjernarbejde-udlandet-sikker-vpn-ai.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **13** | [GDPR και πολιτική μηδενικών καταγραφών (Zero-Logs) χωρίς email ή τηλέφωνο: πώς λειτουργεί ο κωδικός 16 χαρακτήρων](./guides/el/gdpr-zero-logs-choris-email-prostasia.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **13** | [معرفی جامع MCP VPN در YiVPN: پل دسکتاپ، yivpn-agent-cli v2.2.1 و مسیریابی ایمن](./guides/fa/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **13** | [Linux server və Docker konteynerlərində SSH kəsilmədən tək əmrlə proksi qoşulması](./guides/az/linux-docker-ssh-kesilmeden-proksi-agent-cli.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
