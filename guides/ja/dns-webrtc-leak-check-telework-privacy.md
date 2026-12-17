# ブラウザのDNSリーク・WebRTCリークを確認して防ぐ方法：テレワーク環境のプライバシー診断

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/dns-webrtc-leak-check-telework-privacy/)**.

- **Language**: `ja` (日本語) · **Cluster**: `crossborder` · **Updated**: `2026-12-17`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3) · yivpn-agent-cli v2.2.1
- **Keywords**: DNSリーク 確認, WebRTC リーク 防止, テレワーク VPN プライバシー, sing-box 暗号化DNS, Global TUN IPv6, YiVPN

## Key Takeaways (TL;DR)

- ブラウザ拡張プロキシや従来型VPNでは、夜間マンション光（PPPoE/IPv6）やカフェのフリーWi-Fi環境で「ISPへのDNSクエリ漏れ」や「WebRTCによるローカル/実IP露出」が発生しやすい構造的リスクがあります。
- YiVPN v1.0.14（100%オフライン内蔵 sing-box 1.14.3）の Global TUN は OS の名前解決・UDP/STUN 通信・IPv6 ルートを一元管理し、内蔵暗号化DNS経由でリークを遮断します。
- Smart Split（singbox-smart-split）により海外通信の匿名性を保ちつつ、PayPay・マイナポータル・国内ネット銀行は日本の光回線へ DIRECT 直結させることが可能です。
- 登録・クレカ不要の毎日90分無料枠（01:00 JST / 16:00 UTC リセット、切断時一時停止）で即座にリーク診断でき、YiPro（$2.99/月・$6.99/四半期・$21.99/年）なら最大3台同時接続、専用住宅IP（$4.29/月〜）も選択可能です。

## Overview

新幹線やカフェのフリーWi-Fi、あるいは自宅マンションの光回線（PPPoE／IPoE混在環境）からテレワークを行う際、VPN接続アイコンが「オン」になっていても、裏側で **DNSリーク（名前解決の露出）** や **WebRTCリーク（実IPアドレスの露出）** が起きているケースは少なくありません。**YiVPN v1.0.14** は **`sing-box 1.14.3`** コアを 100% オフライン内蔵し、**Global TUN** と **内蔵暗号化DNS** によってブラウザとOS全体の名前解決・STUN通信を統合保護しながら、**`Smart Split`** により **PayPay・マイナポータル・国内ネット銀行** の直結利便性も維持します。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. DNSリークとWebRTCリークとは？日本の回線環境で起きる3つの原因](https://yivpn.net/ja/guides/dns-webrtc-leak-check-telework-privacy/#what-are-dns-webrtc-leaks)
- [2. ブラウザ別：DNS・WebRTCリークのセルフ診断と設定手順](https://yivpn.net/ja/guides/dns-webrtc-leak-check-telework-privacy/#browser-leak-check-guide)
- [3. コマンドラインでのDNS・ルート直結検証（PowerShell / macOS）](https://yivpn.net/ja/guides/dns-webrtc-leak-check-telework-privacy/#cli-dns-route-verification)
- [4. プライバシー保護と PayPay・マイナポータル直結を両立する Smart Split](https://yivpn.net/ja/guides/dns-webrtc-leak-check-telework-privacy/#smart-split-paypay-mynaportal)

## Copyable Diagnostic & Config Snippets

```powershell
# Windows PowerShell：現在のDNSサーバー一覧と名前解決経路の確認
Get-DnsClientServerAddress -AddressFamily IPv4,IPv6 | Where-Object { $_.ServerAddresses.Count -gt 0 }
Resolve-DnsName -Name api.github.com -Type A
```

```bash
# macOS ターミナル：システムのリゾルバ構成（scutil --dns）と経路確認
scutil --dns | grep -E "nameserver|domain" | head -n 20
route -n get 1.1.1.1

# ヘッドレスLinux/コンテナ向け：yivpn-agent-cli v2.2.1 で 127.0.0.1:10808 起動
curl -fsSL https://yivpn.net/vpn-api/yivpn-agent.mjs -o ~/.yivpn-agent/yivpn-agent.mjs
node ~/.yivpn-agent/yivpn-agent.mjs connect --auto-trial --port 10808
```

## Quick FAQ

**Q: VPNをオンにしているのに「DNSリーク」が起きるのはなぜですか？**

Webブラウザの「セキュアDNS（DoH）」が独自にローカル回線側へ解決要求を出したり、Windowsのスマートマルチホーム名前解決やプロキシ拡張の非対応によって、アクセス先ドメインの問い合わせだけがNTTやマンションISPのDNSサーバーへ直接送信されてしまうためです。Global TUNと仮想DNSハイジャックを組み合わせることで防げます。

**Q: ChromeやEdgeでWebRTCリークを完全に防ぐにはブラウザ設定をいじる必要がありますか？**

YiVPN v1.0.14 の Global TUN を有効にしている場合、WebRTCのSTUN/TURNパケットもレイヤー3仮想NICを通過するため、外部サイトへ本来のグローバルIPv4/IPv6アドレスが露出するのを防げます。より厳格なプライバシーを求める場合は、Chrome・Brave・Firefox側のWebRTCポリシー設定を併用すると万全です。

**Q: 暗号化DNSとGlobal TUNを有効にすると、PayPayやマイナポータルが使えなくなりませんか？**

いいえ。YiVPNはオープンソースの singbox-smart-split を統合しており、PayPay・マイナポータル・日本の国内ネット銀行や家庭内LAN（192.168.0.0/16等）は DIRECT（直結）ルートに分離されるため、海外IP判定によるエラーを起こさず通常通り利用できます。

**Q: テレワークのPC・サブ機・スマホをまとめて保護する場合の料金と同時接続台数は？**

まずは登録不要で毎日90分間使える無料枠（毎日01:00 JST / 16:00 UTC リセット、切断時はタイマー一時停止）でブラウザ診断をお試しいただけます。終日接続や最大3台の同時接続が必要な場合は YiPro（$2.99/月・$6.99/四半期・$21.99/年）、固定出口が必要な場合は専用住宅IP（$4.29/月〜）をご利用ください。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [ブラウザのDNSリーク・WebRTCリークを確認して防ぐ方法：テレワーク環境のプライバシー診断](https://yivpn.net/ja/guides/dns-webrtc-leak-check-telework-privacy/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
