# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**165 published guides**, last synced `2026-12-05`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **11** | [晚高峰跨境丢包 30% 怎么救？Hysteria2（QUIC）与 VLESS+REALITY（TCP）双协议实测对比](./guides/zh/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **8** | [YiVPN vs Proton VPN 免費版對比（2026）：每日 90 分鐘低延遲節點 vs 免費擠塞伺服器](./guides/zh-tw/proton-vpn-free.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **10** | [VPN Guide for Expats in Riyadh & Jeddah: Keeping Absher, Nafath & STC Pay Direct](./guides/en/saudi-expat-smart-split-banking-guide.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **8** | [Global TUN или системный прокси: почему терминал, игры и Docker игнорируют обычный VPN](./guides/ru/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **8** | [YiVPN vs Proton VPN 無料版を比較（2026）：毎日90分の低遅延通信と混雑する無料サーバーの違い](./guides/ja/proton-vpn-free.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **8** | [Hysteria2 vs WireGuard vs VLESS+REALITY: 패킷 손실이 심한 해외망·모바일 5G에서 가장 빠른 프로토콜은?](./guides/ko/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **8** | [VPN en español para Estados Unidos (Xfinity, AT&T, T-Mobile): privacidad sin contratos caros desde $2.99/mes](./guides/es/vpn-estados-unidos-espanol-privacidad-sin-contrato.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **8** | [Connexion 4G et fibre instable au Liban : pourquoi QUIC / Hysteria2 tient mieux que les VPN classiques](./guides/fr/liban-connexion-instable-quic-hysteria2.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **8** | [Sicher im DB-ICE-WLAN, am Flughafen Frankfurt & im Hotel: Öffentliches WLAN richtig verschlüsseln](./guides/de/oeffentliches-wlan-ice-flughafen-sicherheit.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **8** | [VPN acessível sem assinatura anual forçada ($2.99/mês) vs VPNs tradicionais caras: guia do código de ativação](./guides/pt/vpn-acessivel-sem-conta-codigo-ativacao.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **8** | [Rallentamenti serali su FTTH e FWA in Italia: Hysteria2 vs WireGuard vs VLESS+REALITY con packet loss](./guides/it/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **8** | [Cursor, Claude Code ve Codex için Terminal Proxy ve Yerel MCP Kurulumu (Geliştirici Rehberi)](./guides/tr/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **8** | [أفضل بروتوكول VPN للإنترنت غير المستقر والـ 4G المتذبذب في لبنان (Ogero و Alfa و Touch)](./guides/ar/lebanon-unstable-internet-hysteria2-guide.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **8** | [Global TUN versus systeemproxy: waarom Docker, WSL2 en games een standaard VPN negeren](./guides/nl/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **8** | [Hysteria2 vs WireGuard vs VLESS+REALITY: vilket protokoll fungerar bäst på svajigt 5G och i sommarstugan?](./guides/sv/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **8** | [YiVPN vs. Proton VPN Free: 90 raske minutter hver dag eller overbelastede gratisservere?](./guides/no/proton-vpn-free.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **8** | [YiVPN vs. Proton VPN Free: 90 hurtige minutter hver dag eller overfyldte gratisservere?](./guides/da/proton-vpn-free.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **8** | [YiVPN vs Proton VPN Free (2026): 90 γρήγορα λεπτά καθημερινά ή υπερφορτωμένοι δωρεάν servers;](./guides/el/proton-vpn-free.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **8** | [رفع مشکل Packet Loss و خطای MTU در اینترنت همراه اول، ایرانسل و مخابرات با تنظیمات QUIC](./guides/fa/fix-packet-loss-mtu-irancell-mci-quic.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **8** | [Heydər Əliyev Hava Limanı, Bakı kafeləri və otellərdə açıq Wi-Fi təhlükəsizliyi təlimatı](./guides/az/aciq-wifi-tehlukesizliyi-hava-limani-kafe.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
