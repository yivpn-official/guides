# YiVPN Official Multilingual Guides (20 Languages)

<p align="center">[English](./README.md) · [简体中文](./README.zh-CN.md) · [Official Guides Hub](https://yivpn.net/en/guides/) · [Download YiVPN](https://yivpn.net/en/download/?ref=github-guides) · [Releases](https://github.com/yivpn-official/yivpn)</p>

Official quick-reference playbooks, diagnostic commands, and FAQ summaries for **[YiVPN (易VPN)](https://yivpn.net/en/)** across **20 languages** (**245 published guides**, last synced `2026-12-13`).

> **Note on Canonical Articles**: Each Markdown file in `guides/<lang>/` is a concise GitHub quick-reference playbook (TL;DR, deep-linked section outline, copyable CLI/PowerShell commands, and FAQ) pointing to its canonical full guide on **[yivpn.net](https://yivpn.net/en/guides/)**.

## Core Technical Coverage

- **Smart Split Tunneling (`sing-box 1.14.3`)**: Keep local banking, e-government IDs (`UAE Pass`, `iDEAL`/`DigiD`, `Mobilt BankID`/`Swish`, `Vipps`, `MitID`, `SPID`, `e-Devlet`, `PayPay`, `Pix`, `Birbank`, domestic China/HK/TW apps) and LAN/NAS direct while encrypting external traffic.
- **AI Tools & Developer Proxy / MCP**: Reliable routing for ChatGPT, Claude, Gemini, Cursor, Claude Code, Codex, Docker, and headless Linux via `Global TUN` and [yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli).
- **High-Loss & Public Wi-Fi Engineering**: `Hysteria2` (QUIC/UDP with `disablePathMTUDiscovery`) and `VLESS+REALITY` (TLS 1.3/TCP) for evening ISP peering congestion, trains, airports, and strict middleboxes.
- **Transparent Privacy & Free Tier**: Offline bundled core, anonymous 16-char activation code (no email required), **90 active minutes free daily** (no sign-up or card), and YiPro plans covering up to **3 concurrent devices**.

## 20-Language Directory

| Code | Language | Playbooks | Latest Guide | Official Hub & RSS |
| :---: | --- | :---: | --- | --- |
| `zh` | [简体中文](./guides/zh/README.md) | **15** | [高校科研党必备：Google Scholar、arXiv、Overleaf 与校园网/知网共存分流指南](./guides/zh/google-scholar-arxiv-campus-smart-split.md) | [Hub](https://yivpn.net/guides/) · [RSS](https://yivpn.net/guides/rss.xml) |
| `zh-tw` | [繁體中文](./guides/zh-tw/README.md) | **12** | [YiVPN vs Mullvad VPN（2026）：免電郵專屬激活碼、$2.99 月費門檻與智能分流深度比較](./guides/zh-tw/mullvad-vpn.md) | [Hub](https://yivpn.net/zh-tw/guides/) · [RSS](https://yivpn.net/zh-tw/guides/rss.xml) |
| `en` | [English](./guides/en/README.md) | **14** | [Hysteria2 vs WireGuard vs VLESS+REALITY: Benchmark on Comcast, AT&T & Hotel Wi-Fi](./guides/en/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/en/guides/) · [RSS](https://yivpn.net/en/guides/rss.xml) |
| `ru` | [Русский](./guides/ru/README.md) | **12** | [YiVPN против Proton VPN Free (2026): 90 быстрых минут каждый день или перегруженные бесплатные узлы?](./guides/ru/proton-vpn-free.md) | [Hub](https://yivpn.net/ru/guides/) · [RSS](https://yivpn.net/ru/guides/rss.xml) |
| `ja` | [日本語](./guides/ja/README.md) | **12** | [メールアドレス登録なしの16桁アクティベーションコード認証とは？個人情報漏洩リスクを最小化して3台で使う方法](./guides/ja/no-email-activation-code-privacy-5-devices.md) | [Hub](https://yivpn.net/ja/guides/) · [RSS](https://yivpn.net/ja/guides/rss.xml) |
| `ko` | [한국어](./guides/ko/README.md) | **12** | [리눅스 서버 및 Docker 컨테이너에서 SSH 끊김 없이 명령어 한 줄로 프록시 연결하기 (yivpn-agent-cli)](./guides/ko/linux-docker-ssh-proxy-agent-cli-ko.md) | [Hub](https://yivpn.net/ko/guides/) · [RSS](https://yivpn.net/ko/guides/rss.xml) |
| `es` | [Español](./guides/es/README.md) | **12** | [¿Qué es una MCP VPN? Permite que tus agentes de IA gestionen su propia red de forma segura](./guides/es/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/es/guides/) · [RSS](https://yivpn.net/es/guides/rss.xml) |
| `fr` | [Français](./guides/fr/README.md) | **12** | [YiVPN vs Proton VPN Gratuit (2026) : 90 minutes rapides chaque jour ou serveurs gratuits saturés ?](./guides/fr/proton-vpn-free.md) | [Hub](https://yivpn.net/fr/guides/) · [RSS](https://yivpn.net/fr/guides/rss.xml) |
| `de` | [Deutsch](./guides/de/README.md) | **12** | [Hysteria2 vs. WireGuard vs. VLESS+REALITY: Welches Protokoll gewinnt bei Mobilfunk und Hotel-WLAN?](./guides/de/hysteria2-vs-wireguard-vs-reality.md) | [Hub](https://yivpn.net/de/guides/) · [RSS](https://yivpn.net/de/guides/rss.xml) |
| `pt` | [Português](./guides/pt/README.md) | **12** | [YiVPN vs Mullvad VPN (2026): privacidade sem e-mail, plano mensal de $2.99 e divisão inteligente](./guides/pt/mullvad-vpn.md) | [Hub](https://yivpn.net/pt/guides/) · [RSS](https://yivpn.net/pt/guides/rss.xml) |
| `it` | [Italiano](./guides/it/README.md) | **12** | [GDPR e architettura Zero-Logs senza account: proteggere fino a 3 dispositivi senza lasciare l'email](./guides/it/gdpr-zero-logs-senza-account-5-dispositivi.md) | [Hub](https://yivpn.net/it/guides/) · [RSS](https://yivpn.net/it/guides/rss.xml) |
| `tr` | [Türkçe](./guides/tr/README.md) | **12** | [Kafe, üniversite (eduroam), havalimanı ve otel Wi-Fi ağlarında veri güvenliği: KVKK ve şifreleme rehberi](./guides/tr/halka-acik-wifi-guvenligi-rehberi.md) | [Hub](https://yivpn.net/tr/guides/) · [RSS](https://yivpn.net/tr/guides/rss.xml) |
| `ar` | [العربية](./guides/ar/README.md) | **12** | [مقارنة YiVPN مع Proton VPN المجاني (2026): 90 دقيقة سريعة يومياً أم خوادم مجانية مزدحمة؟](./guides/ar/proton-vpn-free.md) | [Hub](https://yivpn.net/ar/guides/) · [RSS](https://yivpn.net/ar/guides/rss.xml) |
| `nl` | [Nederlands](./guides/nl/README.md) | **12** | [Thuisnetwerk (Synology NAS, Sonos, netwerkprinters) bereikbaar houden met Global TUN VPN actief](./guides/nl/thuisnetwerk-nas-printer-bereikbaar-met-vpn.md) | [Hub](https://yivpn.net/nl/guides/) · [RSS](https://yivpn.net/nl/guides/rss.xml) |
| `sv` | [Svenska](./guides/sv/README.md) | **12** | [GDPR och noll aktivitetsloggar utan konto: varför en 16-teckens aktiveringskod slår e-postinloggning](./guides/sv/gdpr-noll-loggar-aktiveringskod-vpn.md) | [Hub](https://yivpn.net/sv/guides/) · [RSS](https://yivpn.net/sv/guides/rss.xml) |
| `no` | [Norsk](./guides/no/README.md) | **12** | [Behold tilgang til lokal NAS, Chromecast og nettverksskriver mens Global TUN er aktivert](./guides/no/lokal-nas-skriver-tilgang-med-global-tun.md) | [Hub](https://yivpn.net/no/guides/) · [RSS](https://yivpn.net/no/guides/rss.xml) |
| `da` | [Dansk](./guides/da/README.md) | **12** | [GDPR og nul aktivitetslogs uden brugerkonto: sådan fungerer en 16-tegns aktiveringskode på 3 enheder](./guides/da/gdpr-nul-logs-aktiveringskode-5-enheder.md) | [Hub](https://yivpn.net/da/guides/) · [RSS](https://yivpn.net/da/guides/rss.xml) |
| `el` | [Ελληνικά](./guides/el/README.md) | **12** | [Τι είναι το MCP VPN; Πώς οι AI Agents διαχειρίζονται αυτόματα τη δική τους δικτυακή δρομολόγηση](./guides/el/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/el/guides/) · [RSS](https://yivpn.net/el/guides/rss.xml) |
| `fa` | [فارسی](./guides/fa/README.md) | **12** | [ورود با کد فعال‌سازی ۱۶ کاراکتری بدون نیاز به ایمیل: استفاده هم‌زمان روی ۳ دستگاه و اشتراک‌گذاری آسان](./guides/fa/activation-code-login-5-devices-no-email.md) | [Hub](https://yivpn.net/fa/guides/) · [RSS](https://yivpn.net/fa/guides/rss.xml) |
| `az` | [Azərbaycan](./guides/az/README.md) | **12** | [MCP VPN nədir? Süni intellekt agentlərinin öz şəbəkə marşrutunu avtomatik idarə etməsi](./guides/az/mcp-vpn-ai-agents.md) | [Hub](https://yivpn.net/az/guides/) · [RSS](https://yivpn.net/az/guides/rss.xml) |

## Official YiVPN Repositories

- 📦 **[yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)** — Multi-platform releases (Windows, macOS Universal, Android), Ed25519 updater manifests & SHA-256 checksums.
- 📚 **[yivpn-official/guides](https://github.com/yivpn-official/guides)** — This repository: 20-language networking, AI proxy & split-tunneling playbooks.
- 🤖 **[yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)** — Unified Desktop Local MCP bridge & rootless AI Agent VPN proxy daemon (MIT).
- 🔀 **[yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)** — Open-source `sing-box` Smart Split-Tunneling rule generator (MIT).
- 🤖 **[llms.txt](./llms.txt)** — Machine-readable index for AI assistants & search agents.
