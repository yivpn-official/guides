# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**305 published guides**, last synced `2026-12-19`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **18** | [双旦元旦出行公共 Wi-Fi 安全与官方客户端 SHA-256 / SmartScreen 核验指南](./guides/zh/holiday-travel-wifi-smartscreen-sha256-guide.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **15** | [Windows 安裝 .msi 彈出 SmartScreen 藍框點算？官方 GitHub 雙通道與 SHA-256 校驗教學](./guides/zh-tw/windows-smartscreen-sha256-verify-guide.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **17** | [Self-Hosted WireGuard / Tailscale Exit Node vs YiVPN (2026): Ops Overhead, Packet Loss & MCP](./guides/en/self-hosted-wireguard-vs-yivpn.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **15** | [Безопасность публичного Wi-Fi в аэропортах, отелях и коворкингах: Стамбул, Дубай, Ереван, Алматы](./guides/ru/bezopasnost-publichnogo-wifi-aeroport-otel.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **15** | [Windows SmartScreenの青い警告画面が出たときの安全な確認手順：SHA-256ハッシュと公式GitHub検証](./guides/ja/windows-smartscreen-sha256-github-verify.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **15** | [Windows MSI 설치 시 SmartScreen 파란 경고창 확인법 및 SHA-256 해시 무결성 검증 가이드](./guides/ko/windows-smartscreen-sha256-verify-ko.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **15** | [Cómo verificar descargas con SHA-256 en Windows y Android desde el repositorio oficial en GitHub](./guides/es/verificar-sha256-descarga-oficial-github.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **15** | [Qu'est-ce qu'un VPN MCP ? Permettre à vos agents IA de piloter leur propre routage réseau](./guides/fr/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **15** | [Windows SmartScreen bei MSI-Installern prüfen: SHA-256-Hashes & offizielle GitHub-Releases kontrollieren](./guides/de/windows-msi-sha256-github-release-pruefen.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **15** | [Como verificar instaladores no Windows e Android com SHA-256 e baixar direto do GitHub Releases oficial](./guides/pt/verificar-sha256-download-github-releases.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **15** | [Come verificare i file di installazione MSI e APK tramite hash SHA-256 e GitHub Releases ufficiali](./guides/it/verifica-sha256-github-releases-guida.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **15** | [MCP VPN nedir? Yapay zeka ajanlarının kendi ağ trafiğini otomatik ve güvenli yönetmesi](./guides/tr/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **15** | [ما هو MCP VPN؟ كيف تمنح وكلاء الذكاء الاصطناعي وصولاً شبكياً آمناً ومعزولاً](./guides/ar/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **15** | [Software veilig verifiëren op Windows en macOS: SHA-256 checksums en officiële GitHub Releases](./guides/nl/sha256-verificatie-github-releases-handleiding.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **15** | [Verifiera installationsfiler med SHA-256 på Windows och macOS via officiella GitHub Releases](./guides/sv/verifiera-sha256-github-releases-guide.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **15** | [Slik verifiserer du SHA-256-sjekksummer og laster ned trygt fra offisielle GitHub Releases](./guides/no/verifiser-sha256-github-releases-nedlasting.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **15** | [Sådan tjekker du SHA-256-kontrolsummer på Windows og macOS via officielle GitHub Releases](./guides/da/tjek-sha256-github-releases-vejledning.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **15** | [Επαλήθευση αρχείων εγκατάστασης με SHA-256 και ασφαλής λήψη από το επίσημο GitHub Releases](./guides/el/epalithefsi-sha256-github-releases-odigos.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **15** | [امنیت وای‌فای عمومی در دانشگاه‌ها، کافه‌ها، فرودگاه‌ها و سفرهای خارجی: راهنمای رمزنگاری TLS 1.3](./guides/fa/public-wifi-security-encryption-guide-fa.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **15** | [YiVPN vs Mullvad VPN (2026): anonim kod sistemi, $2.99/ay abunəlik və Smart Split müqayisəsi](./guides/az/mullvad-vpn.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
