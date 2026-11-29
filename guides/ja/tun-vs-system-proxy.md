# Global TUNモードとシステムプロキシの違い：WSL2・Docker・CLIツールがVPNを通らない原因と解決策

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/vs/tun-vs-system-proxy/)**.

- **Language**: `ja` (日本語) · **Cluster**: `comparison` · **Updated**: `2026-11-29`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: Global TUN システムプロキシ 違い, WSL2 VPN 通らない, Docker プロキシ設定, UDP QUIC VPN, Smart Split ルーティング, YiVPN

## Key Takeaways (TL;DR)

- OSの「システムプロキシ」は主にブラウザ向けの案内設定に過ぎず、WSL2・Docker・Git/npm・Claude CodeなどのCLIやUDP/QUIC通信はプロキシを素通りしてNTT・au・NURO回線へ直接抜けてしまいます。
- YiVPN v1.0.14は100%オフライン内蔵のsing-box 1.14.3により、OSネットワーク層（L3）で動作するGlobal TUN（Windows Wintun / macOS utun / Android VpnService）を提供し、環境変数なしで全端末のTCP・UDP・QUICを一括保護します。
- 夜間PPPoEや海外経路の輻輳にはHysteria2（ISRG Root X2短縮証明書チェーン＋disablePathMTUDiscovery）、UDPが制限された社内・学内ネットワークではVLESS+REALITY（TCP/443）へ切り替えることで安定した通信を維持できます。
- Global TUNにSmart Splitを組み合わせることで、PayPay・マイナポータル・国内ネット銀行・RFC1918 LANはローカル直結を維持できます。毎日90分の登録不要無料枠に加え、YiPro（$2.99/mo〜）では最大3台同時接続に対応します。

## Overview

東京や大阪の開発現場、あるいは自宅の **NTTフレッツ光（PPPoE/IPoE）・auひかり・NURO光** 環境で VPN を導入した際、「Chrome などのブラウザは問題なく海外に接続できるのに、**WSL2**・**Docker**・ターミナルの **CLI ツール** や **オンラインゲームの UDP 通話** だけが VPN を素通りしてしまう」というトラブルは定番の悩みです。この現象を根本から解決するには、**「システムプロキシ」** と **「Global TUN モード」** のネットワーク層の違いを正確に理解する必要があります。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. 比較表：Global TUNモードとシステムプロキシの違い](https://yivpn.net/ja/vs/tun-vs-system-proxy/#comparison-table)
- [2. なぜシステムプロキシではWSL2・Docker・CLI・UDPが素通りするのか](https://yivpn.net/ja/vs/tun-vs-system-proxy/#why-system-proxy-fails)
- [3. Layer-3 Global TUNとプロトコル最適化の仕組み](https://yivpn.net/ja/vs/tun-vs-system-proxy/#how-global-tun-works)
- [4. Smart Splitによる国内直結：PayPay・マイナポータル・RFC1918 LANを保護](https://yivpn.net/ja/vs/tun-vs-system-proxy/#smart-split-japan-direct)
- [5. 用途別の選び方と無料枠・YiProプランのご案内](https://yivpn.net/ja/vs/tun-vs-system-proxy/#how-to-choose-and-pricing)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows 11 MSI インストーラーの SHA-256 検証（macOS DMG は 71fdabf0ca5303e1f45a4d8ea7376ebcf65fe308c9ae3cc754f3bda67bcff2fe）
Get-FileHash "$env:USERPROFILE\Downloads\YIVPN_1.0.14_x64.msi" -Algorithm SHA256
# 期待値：412b78aa4affea582e04dc0ce0cb88bff765e0496e5be47e7479edfce9bbbdd2

# WSL2 から海外エンドポイントへの到達性を確認
wsl -e curl -I https://api.github.com
```

```bash
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export NO_PROXY="localhost,127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.jp,.local"
```

## Quick FAQ

**Q: ブラウザでは海外サイトが開けるのに、なぜWSL2のcurlやDocker pullだけVPNを通らずタイムアウトするのですか？**

WindowsのWinINetシステムプロキシはHTTP/HTTPSクライアントが任意で参照する仕組みであり、WSL2の仮想NATインターフェースやDockerデーモン、多くのCLIツールはこれを参照せず物理NICへ直接パケットを送信するためです。Layer-3のGlobal TUNを有効化するとOSのルーティングテーブルレベルで捕捉できます。

**Q: Global TUNをオンにすると、PayPayやマイナポータル、国内の銀行アプリまで海外サーバー経由になってしまいますか？**

いいえ。「Global」は端末内の全プロセスを対象にするという意味であり、すべての通信を海外へ迂回させるわけではありません。YiVPNのSmart Split機能により、PayPay、マイナポータル、国内主要ネット銀行、.jpドメイン、およびRFC1918プライベートLANはローカル回線へ自動直結（DIRECT）されます。

**Q: オンラインゲームやDiscordの音声通話でシステムプロキシが機能しないのはなぜですか？**

ゲームのリアルタイム通信やWebRTC音声通話はUDPパケットを使用しますが、一般的なHTTPシステムプロキシはネイティブUDP転送に対応していないためです。Global TUN＋Hysteria2を有効にすることで、UDPおよびHTTP/3 QUICトラフィックも遅延を抑えてトンネル化できます。

**Q: 管理者権限がない社内PCではどうなりますか？また無料枠のリセット時刻は何時ですか？**

Wintunやutunの仮想NICを作成できない制限環境では、システムプロキシまたはローカルポート（127.0.0.1:10808）への自動フォールバックが利用できます。無料枠はメール・クレカ登録不要で毎日90分間利用でき（切断中はタイマー停止）、毎日日本時間 01:00 JST（16:00 UTC）にリセットされます。YiProは$2.99/mo（$6.99/quarter・$21.99/yr）で最大3台まで同時接続可能です。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [Global TUNモードとシステムプロキシの違い：WSL2・Docker・CLIツールがVPNを通らない原因と解決策](https://yivpn.net/ja/vs/tun-vs-system-proxy/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
