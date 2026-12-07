# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**185 published guides**, last synced `2026-12-07`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **12** | [2026 科学上网方案怎么选：传统订阅机场 vs 一键免配置 VPN 客户端深度对比](./guides/zh/airport-subscription-vs-one-click-vpn.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **9** | [台灣與香港咖啡廳、高鐵、赤鱲角／桃園機場免費 Wi-Fi 安全加密實用指南](./guides/zh-tw/airport-cafe-public-wifi-security-hk-tw.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **11** | [Stop Bell, Rogers & Telus Peak-Hour Throttling in Canada: Encrypted Streaming & PIPEDA Privacy](./guides/en/canada-isp-throttling-privacy-vpn.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **9** | [Автономная установка YiVPN с GitHub Releases и проверка SHA-256 при медленной загрузке сайтов](./guides/ru/skachat-vpn-github-releases-proverka-sha256.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **9** | [YiVPN vs Mullvad VPN（2026）：メアド不要のアクティベーションコード・月額$2.99・Smart Splitを比較](./guides/ja/mullvad-vpn.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **9** | [MCP VPN이란 무엇인가? AI 에이전트가 스스로 네트워크 라우팅을 제어하는 새로운 방식](./guides/ko/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **9** | [YiVPN vs Proton VPN Gratis (2026): ¿90 minutos rápidos cada día o servidores gratuitos saturados?](./guides/es/proton-vpn-free.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **9** | [Wi-Fi public TGV INOUI, aéroports CDG/Orly et hôtels : sécuriser ses sessions professionnelles en 1 clic](./guides/fr/wifi-public-tgv-aeroport-securite.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **9** | [Global TUN vs. System-Proxy erklärt: Warum Docker, WSL2 und CLI-Tools normales VPN ignorieren](./guides/de/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **9** | [YiVPN vs Proton VPN Free (2026): 90 minutos rápidos todos os dias ou servidores gratuitos congestionados?](./guides/pt/proton-vpn-free.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **9** | [YiVPN vs Proton VPN Free (2026): 90 minuti veloci ogni giorno o server gratuiti congestionati?](./guides/it/proton-vpn-free.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **9** | [Global TUN ve Sistem Proxy farkı: Oyunlar, Discord sesi ve terminal neden normal VPN'i görmez?](./guides/tr/tun-vs-system-proxy.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **9** | [إعداد ChatGPT و Claude و Cursor للمطورين والشركات في الخليج بدون حظر IP مع خادم MCP محلي](./guides/ar/ai-coding-tools-proxy.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **9** | [YiVPN vs. Mullvad VPN (2026): anonieme codes, $2,99 per maand en Smart Split vergeleken](./guides/nl/mullvad-vpn.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **9** | [YiVPN vs. Proton VPN Free (2026): 90 snabba minuter varje dag eller överbelastade gratisservrar?](./guides/sv/proton-vpn-free.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **9** | [Hysteria2 vs. WireGuard vs. VLESS+REALITY: hvilken protokoll er raskest på mobilnett og hotell-Wi-Fi?](./guides/no/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **9** | [Hysteria2 vs. WireGuard vs. VLESS+REALITY: hvilken protokol er mest stabil på 5G og hotel-Wi-Fi?](./guides/da/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **9** | [Hysteria2 vs WireGuard vs VLESS+REALITY: ποιο πρωτόκολλο αποδίδει καλύτερα σε 5G και νησιωτικά δίκτυα;](./guides/el/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **9** | [اتصال پروکسی روی سرور لینوکس و Docker با یک دستور بدون قطع شدن SSH (yivpn-agent-cli)](./guides/fa/linux-docker-proxy-without-dropping-ssh.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **9** | [Hysteria2 vs WireGuard vs VLESS+REALITY: Paket itkisi və mobil şəbəkədə hansı protokol daha sürətlidir?](./guides/az/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
