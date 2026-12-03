# 夜間帯のマンション光回線・モバイル5Gの「パケ詰まり」対策：Hysteria2とWireGuardの実測比較

> **Canonical Full Guide**: This GitHub playbook provides the TL;DR summary, deep-linked section outline, copyable diagnostic snippets, and FAQ. Read the complete article with full comparison tables and latest updates on **[yivpn.net](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/)**.

- **Language**: `ja` (日本語) · **Cluster**: `comparison` · **Updated**: `2026-12-03`
- **Tested Environment**: Windows 11 / macOS 15 / Android 15 · YiVPN v1.0.14 (sing-box 1.14.3)
- **Keywords**: パケ詰まり 対策 VPN, マンション 光回線 夜間 遅い, Hysteria2 WireGuard 比較, VLESS REALITY 速度, Smart Split 日本直結, YiVPN

## Key Takeaways (TL;DR)

- 夜間帯（20:00〜24:00）のマンション光回線（NTTフレッツ光・ソフトバンク光・VDSL共有網内PPPoE終端装置の混雑）や、ドコモ5G・auでアンテナピクトは満タンなのに通信が止まる「パケ詰まり」は、5%〜15%のパケットロスとMTU断片化が主な原因です。
- WireGuardはクリーンな回線では高速な一方、キャリアのUDP帯域制御やPMTUDブラックホール、連続パケットロス環境では再送・タイムアウトが増加しがちです。Hysteria2はQUIC/UDPベースの適応型輻輳制御に加え、ISRG Root X2短縮証明書チェーンとdisablePathMTUDiscovery: trueにより高損失時でも高い実効スループットを維持します。
- UDP通信自体が制限される企業Wi-Fiやカフェ回線では、標準HTTPSポート（TCP/443）を用いるVLESS+REALITYへ切り替えることで安定したセッションを継続できます。
- YiVPN v1.0.14はsing-box 1.14.3を100%オフライン内蔵し、Smart SplitでPayPay・マイナポータル・三菱UFJ/三井住友ネット銀行・楽天ペイ・.jpドメインを直結維持。登録不要で毎日90分無料（01:00 JSTリセット）、YiProは$2.99/月（$6.99/3ヶ月・$21.99/年）で3台同時接続に対応します。

## Overview

夜間帯（20:00〜24:00）に **マンション光回線（NTTフレッツ光・ソフトバンク光などのPPPoE／建物内VDSL共有区間）** を使っていると突然Web会議や海外開発ツールの応答が止まる、あるいは **ドコモ5G・au** でアンテナ表示が最大なのに読み込みが進まない——いわゆる**「パケ詰まり」**に悩まされている方は少なくありません。本記事では、同一環境下でパケットロスを人工的に変化（0% / 5% / 15%）させたベンチマークをもとに、**Hysteria2・WireGuard・VLESS+REALITY** の3方式を比較し、日本国内の金融・決済サービスを止めずに快適化する設定を解説します。

## Full Guide Outline (Deep Links to yivpn.net)

- [1. 夜間マンション光回線とモバイル5Gで「パケ詰まり」が起きる技術的背景](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/#why-packet-stalling-occurs)
- [2. 0% / 5% / 15% パケットロス実測ベンチマーク：Hysteria2 vs WireGuard vs VLESS+REALITY](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/#protocol-loss-benchmark)
- [3. Smart SplitでPayPay・マイナポータル・メガバンクを日本回線へ直結維持](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/#smart-split-japan-direct)
- [4. ターミナルから現在のMTU・ルート・国内直結レスポンスを検証する](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/#verify-mtu-and-routing)
- [5. プラン選定と複数デバイスでの運用ポイント](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/#plans-and-summary)

## Copyable Diagnostic & Config Snippets

```bash
# 1. 海外ノード経由の接続プロトコルと出口地域（loc=）を確認
curl -s https://www.cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|http=|tls="

# 2. 国内サービス（.jp）の応答速度と直結IPを確認（遅延が数ミリ秒〜十数ミリ秒であれば直結成功）
curl -o /dev/null -s -w "JP_Bank_TTFB: %{time_starttransfer}s\n" https://www.bk.mufg.jp
curl -o /dev/null -s -w "MynaPortal_TTFB: %{time_starttransfer}s\n" https://myna.go.jp

# 3. IPv4の大きなパケットが断片化せず通過できるかを確認（macOS/Linux向け、Windowsは ping -f -l 1400）
ping -c 4 -s 1372 1.1.1.1
```

## Quick FAQ

**Q: ドコモ5Gやauでアンテナ表示は立っているのに、VPN接続時に「パケ詰まり」が起きるのはなぜですか？**

都市部の駅周辺や夜間帯では、基地局のリソース逼迫やキャリア網内のMTU（最大転送単位）差異によってUDPパケットが欠落・遅延しやすくなります。特にPath MTU Discoveryがブロックされる環境では、大きめの暗号化パケットが途中で破棄されるブラックホール現象が発生し、通信が数秒〜数十秒停止したように見えます。

**Q: マンションのPPPoE混雑とWireGuard・Hysteria2の相性はどう違いますか？**

夜間帯のPPPoE網終端装置（NTE）が混雑してパケットロスが5%を超えると、従来型プロトコルや標準設定のWireGuardは実効速度やレスポンスが急落しやすくなります。Hysteria2はQUICの輻輳制御を高速ネットワーク向けに最適化し、さらにYiVPNではISRG Root X2短縮証明書チェーンとdisablePathMTUDiscovery: true（mode: auto）を適用しているため、混雑下でも動画再生やSSH操作が途切れにくくなります。

**Q: VPNをオンにしたままPayPay、マイナポータル、三菱UFJや三井住友銀行を使えますか？**

はい。YiVPNのSmart Split（スマートスプリット）を有効にしておけば、PayPay、マイナポータル（MynaPortal）、三菱UFJ銀行・三井住友銀行のネットバンキング、楽天ペイ、および主要な.jpドメインは海外ノードを経由せず日本国内回線へ直接ルーティング（DIRECT）されるため、海外IPによる決済エラーやセキュリティ警告を防げます。

**Q: 無料利用枠と有料プラン（YiPro）の仕様を教えてください。**

会員登録・メールアドレス・クレジットカード不要で、毎日90分間のアクティブ無料枠を利用できます（切断中はタイマー停止、毎日日本時間01:00 JST＝16:00 UTCにリセット）。常時利用向けのYiProプランは$2.99/月（$6.99/3ヶ月・$21.99/年）で最大3台まで同時接続でき、固定IP用途向けの専用住宅IP（$4.29/月）も用意されています。

---

### Official Links & Resources

- **Read Full Guide on yivpn.net**: [夜間帯のマンション光回線・モバイル5Gの「パケ詰まり」対策：Hysteria2とWireGuardの実測比較](https://yivpn.net/ja/guides/hysteria2-vs-wireguard-vs-reality/)
- **日本語 Guides Hub**: [https://yivpn.net/ja/guides/](https://yivpn.net/ja/guides/) · [RSS Feed](https://yivpn.net/ja/guides/rss.xml)
- **Download YiVPN (90 Min Free Daily, No Sign-Up)**: [https://yivpn.net/ja/download/?ref=github-guides](https://yivpn.net/ja/download/?ref=github-guides)
- **Official Website (日本語)**: [https://yivpn.net/ja/](https://yivpn.net/ja/)
- **Official Releases & SHA-256 Checksums**: [yivpn-official/yivpn](https://github.com/yivpn-official/yivpn)
- **Open-Source Smart Split Rules**: [yivpn-official/singbox-smart-split](https://github.com/yivpn-official/singbox-smart-split)
- **AI Agent CLI & Local MCP**: [yivpn-official/yivpn-agent-cli](https://github.com/yivpn-official/yivpn-agent-cli)
