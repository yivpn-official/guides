# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**225 published guides**, last synced `2026-12-11`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **14** | [易VPN 2026 年 11 月电信/联通/移动三网跨境延迟与稳定性实测月报](./guides/zh/china-three-isp-latency-report-2026-11.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **11** | [雲端伺服器與 Docker 拉唔郁 GitHub／HuggingFace？一行指令唔斷 SSH 接入代理（yivpn-agent-cli）](./guides/zh-tw/linux-docker-github-proxy-agent-cli.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **13** | [Public Wi-Fi & Broadband Privacy in Ireland (Eir, Virgin Media IE, Vodafone): Zero-Log VPN Setup](./guides/en/ireland-broadband-public-wifi-privacy.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **11** | [Ежедневный бесплатный лимит 90 минут и вход по коду активации: как пользоваться без зарубежной карты](./guides/ru/vhod-po-kodu-aktivacii-i-besplatnyi-tarif.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **11** | [Linuxサーバー・Docker環境でSSHを切断せずに1コマンドでプロキシを通す方法（yivpn-agent-cli）](./guides/ja/linux-docker-ssh-proxy-yivpn-agent-cli.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **11** | [해외 출장·여행(중국·베트남·중동) 전 필수 VPN 세팅 및 공식 GitHub 오프라인 설치 파일 준비법](./guides/ko/overseas-business-trip-vpn-offline-setup.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **11** | [YiVPN vs Mullvad VPN (2026): código de activación sin correo, precio desde $2.99/mes y Smart Split](./guides/es/mullvad-vpn.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **11** | [Global TUN vs Proxy système : pourquoi le terminal, Docker et les appels vocaux ignorent votre VPN](./guides/fr/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **11** | [YiVPN vs. Mullvad VPN im Vergleich (2026): Account-Codes, 2,99 $-Tarif, Smart Split & Gratis-Kontingent](./guides/de/mullvad-vpn.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **11** | [Trabalho remoto para empresas dos EUA e Europa: conexão estável para GitHub, Slack, AWS e ferramentas de IA](./guides/pt/trabalho-remoto-exterior-conexao-estavel-ia.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **11** | [Cos’è una MCP VPN? Come gli agenti IA gestiscono in autonomia il proprio routing di rete](./guides/it/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **11** | [YiVPN vs Proton VPN Free (2026): Günlük 90 dk hızlı erişim mi, yoğun ücretsiz sunucular mı?](./guides/tr/proton-vpn-free.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **11** | [أمان شبكات الواي فاي العامة في مطارات دبي والدوحة والرياض والفنادق: دليل الحماية العملية](./guides/ar/gulf-airports-hotels-public-wifi-security.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **11** | [Hysteria2 vs. WireGuard vs. VLESS+REALITY: welk protocol presteert het best op 5G en hotel-wifi?](./guides/nl/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **11** | [Vad är en MCP-VPN? Låt AI-agenter hantera sin egen nätverkstrafik säkert och automatiskt](./guides/sv/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **11** | [Hva er en MCP-VPN? Slik styrer AI-agenter sin egen nettverksruting automatisk](./guides/no/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **11** | [Hvad er en MCP-VPN? Lad dine AI-agenter styre deres egen netværksrouting sikkert](./guides/da/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **11** | [YiVPN vs Mullvad VPN (2026): ανώνυμος κωδικός ενεργοποίησης, $2.99/μήνα και έξυπνος διαχωρισμός κίνησης](./guides/el/mullvad-vpn.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **11** | [آموزش قوانین مسیریابی در sing-box 1.14: جلوگیری از نشت DNS و تفکیک دامنه‌های داخلی و خارجی](./guides/fa/singbox-routing-rules-dns-leak-prevention.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **11** | [E-poçtsuz 16 simvollu aktivasiya kodu ilə giriş: $2.99/ay və eyni vaxtda 3 cihaz dəstəyi](./guides/az/aktivasiya-kodu-ile-qeydiyyatsiz-vpn-5-cihaz.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
